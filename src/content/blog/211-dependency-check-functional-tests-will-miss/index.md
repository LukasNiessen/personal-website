---
title: "The Dependency Check Your Functional Tests Will Miss"
summary: "A feature can pass every assertion and still add a dependency your team decided against. Here's why functional tests can't see that and how a small architecture test in Python catches it."
date: "Dec 25 2026"
tags:
  - Testing
  - Software Architecture
  - Python
  - ArchUnitPython
  - AI
---

# The Dependency Check Your Functional Tests Will Miss

A green test suite tells you one thing: the code does what the tests expect. It doesn't tell you whether the code is built the way your team decided. Most of the time that's fine, because a feature that works usually also sits in the right place and imports the right things. Sometimes it doesn't, and then the suite has nothing to say about it.

Let's get concrete. Say your team decided that checkout code never calls another service directly. Everything that goes over the network goes through one small module in `shop/integrations`, because that module sets a timeout. A checkout that hangs because the carrier's API is slow is worse than one that shows an error after three seconds. (Every network call needs a timeout, by the way. I've written about [why failing fast beats waiting](/blog/151-failing-fast/) before.)

Now a ticket comes in: show the shipping cost from the carrier's API at checkout. Someone implements it and writes two tests. Both pass. The diff is small, the pipeline is green. And the feature does exactly what the team decided against.

So let's look at why the usual safeguards wave this through, and then build a test that doesn't. All code and output below come from real runs.

## The Feature

This is the module the team agreed on, `shop/integrations/http_client.py`:

```python
import json
import urllib.request

TIMEOUT_SECONDS = 3


def get_json(url):
    with urllib.request.urlopen(url, timeout=TIMEOUT_SECONDS) as response:
        return json.load(response)
```

A real one would also deal with retries and logging, but the timeout is all we need here.

And this is the new feature, `shop/checkout/shipping.py`:

```python
import json
import urllib.request

QUOTE_URL = "https://carrier.example.com/quote?postcode="


def shipping_cents(postcode):
    with urllib.request.urlopen(QUOTE_URL + postcode) as response:
        return json.load(response)["price_cents"]
```

Looked at on its own, this code is fine. It's short and it works. The problem is line 2. With `import urllib.request`, checkout talks to the network by itself, and the call below it passes no timeout. Then `urlopen` falls back to Python's global default for sockets, which is `None` unless someone changed it. So no timeout at all. When the carrier stops answering, checkout waits with it.

The feature came with two tests, `tests/test_shipping.py`:

```python
import io
import unittest
from unittest.mock import patch

from shop.checkout.shipping import shipping_cents


class ShippingCostTest(unittest.TestCase):
    @patch("urllib.request.urlopen")
    def test_returns_the_carrier_price(self, urlopen):
        urlopen.return_value = io.BytesIO(b'{"price_cents": 495}')
        self.assertEqual(shipping_cents("10115"), 495)

    @patch("urllib.request.urlopen")
    def test_sends_the_postcode(self, urlopen):
        urlopen.return_value = io.BytesIO(b'{"price_cents": 495}')
        shipping_cents("10115")
        self.assertTrue(urlopen.call_args.args[0].endswith("postcode=10115"))
```

```
$ python -m unittest tests.test_shipping
..
----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK
```

Green. And rightly so, the feature works

## Why Nothing Complains

Each of these tests compares what the code does with an expectation: the price comes from the carrier, the request carries the postcode. That expectation is called the test oracle. For a functional test, the oracle is behavior, meaning what a call returns and what goes out at the edges of the system.

Which module imports which isn't behavior. Run these tests against the shortcut and against a version that goes through `shop/integrations`, and you get the same price and the same URL both times. The tests can't tell the two apart. I'd argue they shouldn't, either. Good tests describe what the system does, which is what lets you refactor with the suite as your safety net (more on that in my [TDD and BDD article](/blog/103-tdd-bdd-explained/)). Tests that broke every time an import moved would be tests nobody trusts.

Coverage doesn't help either. An import runs when its module is loaded, so it counts as executed. Run the two tests under Python's built-in `trace` module and the first lines of its report look like this:

```
    1: import json
    1: import urllib.request
```

Covered means the line ran. That's all it means.

Code review might catch it, if the reviewer knows the decision and reads the imports. The tests even contain a hint. Their patch target is `urllib.request.urlopen`, so they had to fake the network below the gateway. If you know the decision, that makes you look twice. If you don't, it's one more mock in a small diff.

And the decision itself? Maybe someone wrote an [architecture decision record](/blog/149-architecture-decision-process/) for it, which is good, because it keeps the why. But a document can't fail a build.

So couldn't a test assert the timeout? For this one function, sure. Patch `urlopen`, call `shipping_cents` and check that a timeout was passed. But someone has to think of that test, and the person who skipped the gateway is the least likely to. The next feature that skips it comes with its own tests, written by someone who didn't think of it either. A functional test only protects the behavior somebody thought of, while a rule about imports covers every file it selects, including the ones nobody has written yet.

## Why Agents Make It More Likely

With coding agents, this gets more common. An agent writes the feature and its tests in one go, from the same understanding of the ticket. If that understanding doesn't include the decision about `shop/integrations`, the tests won't include it either. They check what the agent built, so they pass pretty much by construction.

The agent may well know the decision, too. Put it in `AGENTS.md` and on most tickets it will follow it. But on a narrow ticket like this one, the shortest path to a working feature runs straight past the gateway, and a working feature is what the agent is going for. An instruction raises the odds that it respects the decision. A failing test is a different kind of thing: the ticket isn't done while it's red.

There's data on this as well. In a [controlled study](https://www.archunit.net/research/death-by-a-thousand-imports/) I co-authored, coding agents worked through tickets in three TypeScript codebases, with and without architecture tests in the suite. Hidden acceptance tests, which checked that each feature worked, passed at the same rate in both conditions. The architecture fared differently: 6 of 96 tickets broke a rule without the tests and none did with them. Note: the study tested ArchUnitTS, the TypeScript sibling of the library I use below, and we commissioned it ourselves. It's a preprint with only a handful of violations in total, so weigh it accordingly.

## A Test That Reads Imports

So the decision needs a test with a different oracle, one that looks at imports instead of behavior. I'll use [ArchUnitPython](https://github.com/LukasNiessen/ArchUnitPython) for that. To be upfront: I created it and I maintain it. It's open source (MIT) and was downloaded about 87,000 times from PyPI in the last 30 days. Other tools can do this too, there's a short list near the end.

Here's the test, `tests/test_architecture.py`:

```python
import unittest

from archunitpython import assert_passes, project_files


class ArchitectureTest(unittest.TestCase):
    def test_checkout_calls_other_services_only_through_integrations(self):
        rule = (
            project_files(".")
            .in_path("shop/checkout/**")
            .should_not()
            .depend_on_external_modules()
            .matching("urllib*")
            .because(
                "checkout reaches other services only through "
                "shop.integrations, which sets a timeout"
            )
        )
        assert_passes(rule)
```

Read it from top to bottom and you get the decision itself: files under `shop/checkout` should not depend on external modules matching `urllib*`, because checkout reaches other services only through `shop.integrations`. `project_files(".")` points at the folder that contains `shop/`, which is where the tests run from.

ArchUnitPython doesn't import or execute your code. It parses each file with the standard library's `ast` module and builds a graph from the imports. And since the rule is a normal unittest test, it runs in the same `python -m unittest` as the functional tests, without an extra CI step (pytest picks it up too).

The star in `urllib*` matters. I'll get to that.

## Running It Against the Shortcut

Here's the whole suite with the shortcut still in place. I cut the traceback frames, they only show local file paths:

```
$ python -m unittest
F..
======================================================================
FAIL: test_checkout_calls_other_services_only_through_integrations (tests.test_architecture.ArchitectureTest.test_checkout_calls_other_services_only_through_integrations)
----------------------------------------------------------------------
Traceback (most recent call last):
  ...
AssertionError: Found 1 architecture violation(s):

Rule: files in path 'shop/checkout/**' should not depend on external modules matching 'urllib*'
Because: checkout reaches other services only through shop.integrations, which sets a timeout
Compiled: 'shop/checkout/**' = /(?s:shop/checkout/.*)\Z/
          'urllib*' = /(?s:urllib.*)\Z/

  1. External module dependency violation
     shop/checkout/shipping.py:2:1 -> urllib.request   import urllib.request

Architecture rules record deliberate design decisions, so usually the right fix is to change the code. Edit, skip or loosen this rule only if your task includes that, or if you are sure the rule itself is wrong or outdated. Changing or working around a rule just to make the tests pass or to get unblocked is never the right fix.

----------------------------------------------------------------------
Ran 3 tests in 0.002s

FAILED (failures=1)
```

`F..` means two functional tests passed and one architecture test failed. Both verdicts are correct, they just answer different questions.

The message is written so you can act on it right away. It names the rule and the reason from `.because()`. It points at line 2, column 1 of `shop/checkout/shipping.py` and quotes the import. The `Compiled` lines show the regular expressions the glob patterns turned into, which helps when a pattern matches something other than what you meant.

The last paragraph is there for coding agents. When an architecture test fails, the quickest way back to green is often to loosen the rule. That paragraph tells the agent (and any human in a hurry) that changing the code is usually the right move.

## The Fix

The fix is the boring one. Use the gateway:

```python
from shop.integrations.http_client import get_json

QUOTE_URL = "https://carrier.example.com/quote?postcode="


def shipping_cents(postcode):
    return get_json(QUOTE_URL + postcode)["price_cents"]
```

```
$ python -m unittest
...
----------------------------------------------------------------------
Ran 3 tests in 0.002s

OK
```

Look at what didn't change: the functional tests. Same two tests, same patch target, green before the fix and green after it. They still pass because the gateway calls `urllib.request.urlopen` underneath, so the mock sits in the same place. The only verdict that flipped belongs to the architecture test, which is exactly the split you want.

Also note that the rule doesn't mind `shop.integrations` importing `urllib` itself. It looks at the direct imports of the files it selects, so the sanctioned route stays legal.

## See It Fail Before You Trust It

A new rule that passes doesn't prove much until you've seen it fail. Same idea as the red in red-green-refactor: if a test has never been red, you don't know whether it checks what you think it checks.

Here's how that can go wrong. ArchUnitPython records an external dependency under the module name as written in the import. `import urllib.request` shows up as `urllib.request`, but `from urllib import request` shows up as `urllib`. Same module, two spellings. Say the rule matched `"urllib.request"`, without the star, and the shortcut used the second spelling:

```python
import json
from urllib import request

QUOTE_URL = "https://carrier.example.com/quote?postcode="


def shipping_cents(postcode):
    with request.urlopen(QUOTE_URL + postcode) as response:
        return json.load(response)["price_cents"]
```

```
$ python -m unittest tests.test_architecture
.
----------------------------------------------------------------------
Ran 1 test in 0.002s

OK
```

Green, with the shortcut right there in the code. With `urllib*` the same file fails. The violation reads:

```
     shop/checkout/shipping.py:2:1 -> urllib   from urllib import request
```

The star would also flag `urllib.parse`, which this checkout doesn't use. And if you want to keep other HTTP clients out of checkout as well, call `.matching()` again for each of them, for example `.matching("requests*")` and `.matching("httpx*")`. An import that matches any of the patterns is a violation.

The other way to get a red is to plant the violation yourself. Drop a file into `shop/checkout` that does nothing but `import urllib.request`, run the architecture test and remove the file again. The run in between gives you this:

```
  1. External module dependency violation
     shop/checkout/seeded_fault.py:1:1 -> urllib.request   import urllib.request
```

The same file in a new subfolder like `shop/checkout/carriers/` fails the same way, because `**` matches at any depth. If you know mutation testing, this is a small manual version of it: break the code on purpose and check that a test notices. Takes a minute, and afterwards you know the green means something

## What It Won't Catch

The rule reads source code, so it sees what's written in the files. That's import statements, and also `importlib.import_module("urllib.request")` with the module name as a string literal. Put the name in a variable first and the test stays green. Rare in checkout code, but worth knowing.

It also doesn't check that the gateway really sets a timeout. That's a job for an ordinary functional test of `get_json`. The rule only makes sure checkout goes through it.

And it protects exactly what you encode. Checkout opening a raw `socket` isn't covered by `urllib*`. If that matters in your codebase, add it to the rule.

## Other Tools

Nothing here is specific to ArchUnitPython. In Python, the best-known alternative is [import-linter](https://import-linter.readthedocs.io/). You write contracts in a config file and run `lint-imports`, for example in CI, and a [forbidden contract](https://import-linter.readthedocs.io/en/stable/contract_types/forbidden/) expresses this exact decision. One difference worth knowing: according to its docs, a forbidden contract also checks indirect imports by default. So checkout importing `shop.integrations`, which in turn imports `urllib`, would count as a violation, although that's the route the team wants. Setting `allow_indirect_imports` turns this off for the contract. In other situations that strictness is exactly what you want.

IMO the choice comes down to where you want the rules to live: in configuration with import-linter or in the test suite with ArchUnitPython, where they fail like any other test. If your team already runs import-linter, put the contract there.

Other languages have the same thing. Java has had [ArchUnit](https://www.archunit.org/) for years, and for TypeScript there's [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) and [ArchUnitTS](https://github.com/LukasNiessen/ArchUnitTS), which I also maintain.

## Start With One Decision

You don't need a full architecture model to start. Pick one decision that already has a reason behind it, ideally one that has been broken before. Write it as "files in X should not import Y", put the reason into `.because()` and make it fail once on purpose. From then on it's just another test in the suite, and it runs on every change, including the ones nobody reviewed very closely

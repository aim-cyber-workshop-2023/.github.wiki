# Verifying CAS algorithms modulo lower levels

On Tuesday afternoon we talked about the following scenario:
* I want to write a new algorithm for a computer algebra system.
* It relies on lower level algorithm, which need to be fast, and do not have verified implementations.
* Nevertheless I would like to write a verification of the new algorithm, modulo assumptions about the lower levels.

Our proposal was to write the new algorithm in Lean, calling the lower level algorithms either via FFI or API calls,
and to dynamically add axioms specifying the behaviour of these calls.

## Demo 

We made a quick demo. Here the lower level algorithm is Sage's implementation of integer factorization. The higher level algorithm is deciding whether `a` is primitive root modulo a prime `p`.

You can see the complete demo, including running code from Sage in Lean, and verifying the algorithm, at
https://github.com/aim-cyber-workshop-2023/lean-sage/blob/main/LeanSage/Demo.lean

## Scaling

It would be great to have "header files" that are machine readable in Lean, to automatically generate both these calls, and the appropriate axioms describing their behaviour.

## Deployment

After implementation and verification, we want to be able to invoke the new algorithm in the original CAS. We haven't explored this in detail yet, but some ideas:
* Compile the Lean algorithm to a binary, and invoke that directly from the CAS. (But how to make sure that Lean's invocation of the lower level algorithm doesn't spin up a second copy of the CAS system?)
* Compile the Lean algorithm to Python / C / etc, using a process that "cancels" our wrapper around the call to the lower level algorithm, and then incorporate this into the source of the CAS, merely linking to the Lean source code and verification.

## Mathlib pull requests

* Preparation for the `@[csimp]` attribute allowing fast modular exponentation: https://github.com/leanprover-community/mathlib4/pull/8884
* Exponentiation by repeated squaring at runtime in all Mathlib monoids: https://github.com/leanprover-community/mathlib4/pull/8885

## Adding a CAS Tool to Lurch

As a separate but related example, there is also now a implementation of a prototype for a CAS rule in Lurch.  All of the hooks were implemented and a test document successfully used a js CAS (Algebrite) to validate some simple propositions.

* The implementation is in the routine `processCAS` in [this file](https://github.com/lurchmath/lde/blob/compact-validation-test/src/experimental/global-validation.js) in the Lurch experimental branch.
* It successfully validates this test in Lurch.
```
{   
    Declare prime or is 
    23 is prime by CAS("isprime(23)")
    91 is prime by CAS("isprime(91)")
}
```
* Still to do is to create a function that creates the argument to the CAS from the proposition itself, e.g. to compute the CAS argument `"isprime(23)"` from the Lurch proposition `23 is prime`.
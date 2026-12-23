# Clock Arithmetic

## What It Is

Exact, inspectable BigInt number theory underneath RSA and finite-field Diffie–Hellman: modular arithmetic, extended Euclid, Euler φ, multiplicative orders, generators, subgroups, generalized CRT and Montgomery reduction. The computations check their own preconditions and use independent routes where feasible. This is a small-number teaching lab, not production cryptography.

## Exhibits

1. **Wrap around:** reduce signed integers; draw discrete clocks through modulus 24 and residue strips above it; inspect addition and multiplication tables through 13.
2. **Undo multiplication:** step Euclid, check every Bézout row, derive a normalized inverse, and recognize shared-factor failures.
3. **Count units:** compare enumeration with the prime-factor formula. Unit lists paginate in groups of 200; the exact count includes all units.
4. **Watch powers cycle:** compare a walk with divisor-based order computation, check Euler/Fermat/Lagrange, and observe that Euler can hold for a cycle of length two.
5. **Generators and subgroups:** inspect every element’s order and every prime-factor generator check. A toy DH separates the possible-secret count from the number of guesses actually used. These measurements concern the selected base. Deployed finite-field DH also requires vetted group parameters and the protocol’s checks on received peer public values. [RFC 7919 §5.1](https://www.rfc-editor.org/rfc/rfc7919.html#section-5.1).
6. **Recombine remainders:** step generalized CRT, reject incompatible congruences, deduplicate repeats, and use the lcm for compatible noncoprime moduli.
7. **Montgomery multiplication:** choose an explicit power-of-two radix, encode through REDC, inspect low-word cancellation, radix shifting and final subtraction, keep a product-and-square chain encoded, then decode once. A fixed 4,096-operation comparison measures setup, ordinary repeated work, Montgomery repeated work and final decoding separately.

## When to Use It

Use it to learn the arithmetic vocabulary before RSA, finite-field DH or discrete-log attacks. Predict each outcome before computing and compare the counterexamples. Do **not** use it to generate or protect real keys, test large numbers for primality, or benchmark real cryptographic attacks.

## Live Demo

[Open Clock Arithmetic](https://systemslibrarian.github.io/crypto-lab-clock-arithmetic/). Predict first, then click Compute or an example to inspect every computed row. Each reveal answers its own fixed prediction using the arithmetic modules. Input changes cancel the Worker and retire dependent results; a no-op leaves them intact.

## What Can Go Wrong

An inverse requires gcd one. Euler requires a unit. A whole-group generator must pass the check for every prime dividing the group order. A proper prime-order subgroup is useful, while an order-two DH base is too small. Generalized CRT requires the gcd to divide each difference. The power-of-two Montgomery specialization requires odd N, R > N and the inverse-derived constant N′; the unreduced REDC candidate may still require one final subtraction. Correct mathematical refusals are informational; route disagreements and the deliberately tiny DH space are alarms.

The negative fixture uses a = 22 modulo 23: Euler, Fermat, divisibility of the order and return to one all pass, while only two shared secrets are possible. Passing a theorem’s precondition does not establish a useful cryptographic group size.

## Real-World Usage

RSA computes its private exponent using an inverse and often recombines CRT residues. [RFC 7919 Appendix A.1](https://www.rfc-editor.org/rfc/rfc7919.html#appendix-A.1) specifies FFDHE’s g = 2 and prime subgroup order q = (p−1)/2. The p = 23 examples here are arithmetic models, not deployed parameters. [Montgomery’s original 1985 paper](https://doi.org/10.1090/S0025-5718-1985-0777282-X) defines the residue representation and REDC method used in exhibit 7. Sunzi’s classical remainder problem supplies the CRT default; no historical date is asserted. Paar and Pelzl, *Understanding Cryptography* (2010), §§1.4, 6.3, 7.5.2 and 8.2 supply teaching context; no text or worked example is reproduced.

## How to Run Locally

```bash
npm ci
npm run dev
```

## Build & Verify

```bash
npm ci
npm test
npm run build
npx playwright install chromium
npx playwright test --retries=0
node scripts/check-mutations.mjs
```

Fifty-nine unit cases include the original exhaustive arithmetic checks plus independent Montgomery REDC calculations, every valid T for N = 17, every input pair for every odd modulus through 99, explicit raw-candidate/final-subtraction traces, both sides of the 2³⁹ radix transition, the full 10¹² modulus boundary, invalid modulus/radix combinations, conversion through R², chained multiplication and identical fixed-work schedules. The original core ranges and pinned mathematical values are unchanged.

The 38 browser claims independently recompute reductions, multiplication-row permutations, Bézout identities, inverse ranges, unit counts, power walks, every prime-factor generator check, subgroup members, DH search space and guess position, CRT inverses/substitutions, and the Montgomery trace, chain and fixed-work result. The N = 9 fixture requires raw candidate 9 followed by subtraction to 0; the negative-input fixture requires canonical result 2 and every verdict to pass. Invalid even/unit/over-budget moduli, too-small radices and non-power-of-two radices have named informational refusals. The existing negative act-4 fixture and cancellation/input-budget gates remain intact.

Two accessibility tests scan every act and example at 1280px and 320px, including Montgomery’s valid traces and refusal states, arrival before computation, reveals and the composite counterexample. They retain axe, measured contrast, focus, hidden-state and overflow gates and the existing non-text baseline.

The mutation runner requires committed source and records 38 concrete mutations, including ten Montgomery cases and the existing two-patch cancellation mutation. Before building, it proves that every mutation owner selects exactly one browser test. Each case must pass that named baseline, produce a non-empty source diff, compile and move the bundle hash, fail by an assertion, then restore the exact bundle and pass again. It rejects missing/duplicate anchors, build failures, infrastructure errors, timeouts, empty/multiple selections, skips and retries as kills. Hosted CI preserves complete JSON and per-case logs after a successful gate, or whatever partial evidence was generated by an in-loop failure; failures before artifact creation remain visible in the workflow step log.


## Performance

Heavy computations and HTML preparation run in a cancellable Worker; the page reports their measured elapsed time. The Montgomery exhibit additionally separates context/encoding setup, an ordinary 4,096-operation loop, the matching encoded loop and final decoding. The encoded loop executes the implementation’s validation and trace-object work on every operation, so its single-run values are neither a general benchmark nor a constant-time claim. Factorisation is exact trial division through 10¹², counting through 10⁶, prime-group enumeration through 10⁴, and displayed wrap/walk experiments through modulus 10⁴. Inputs above the declared budget are refused. BigInt arithmetic stays exact above 2⁵³. Large unit lists are paginated, and wide data regions are keyboard-scrollable. Subgroup construction reuses one primitive root across every divisor instead of enumerating all generators again for each subgroup.

## Further reading

<!-- BEGIN GENERATED FURTHER READING -->

The research papers and specifications behind this lab: where each construction comes from, the attacks and analyses that test it, and the standards it follows. Each note says what that source adds to this lab.

- **Montgomery multiplication.** Peter L. Montgomery. Modular multiplication without trial division. Mathematics of Computation, 1985, pp. 519-521. [doi:10.1090/S0025-5718-1985-0777282-X](https://doi.org/10.1090/S0025-5718-1985-0777282-X). The original multiplication-method paper already cited by the arithmetic exhibit.
- **Arithmetic teaching context.** Christof Paar, Jan Pelzl. Understanding Cryptography. Springer, 2010. [doi:10.1007/978-3-642-04101-3](https://doi.org/10.1007/978-3-642-04101-3). The first edition already cited by this lab; this DOI identifies the whole 2010 textbook.
- **Pohlig–Hellman discrete logarithms.** Stephen C. Pohlig, Martin E. Hellman. An Improved Algorithm for Computing Logarithms over GF(p) and Its Cryptographic Significance. IEEE Transactions on Information Theory 24(1), 1978, pp. 106-110. [doi:10.1109/tit.1978.1055817](https://doi.org/10.1109/tit.1978.1055817). Computes discrete logarithms modulo p quickly when p − 1 has only small prime factors and says such p must be avoided: the prime factors of the group order that exhibits 4 and 5 use to find orders and test generators also decide how hard the discrete logarithm is.
- **Key-recovery attack in a prime-order subgroup.** Chae Hoon Lim, Pil Joong Lee. A Key Recovery Attack on Discrete Log-based Schemes Using a Prime Order Subgroup. Advances in Cryptology – CRYPTO 1997, LNCS 1294, 1997, pp. 249-263. [doi:10.1007/bfb0052240](https://doi.org/10.1007/bfb0052240). A key-recovery attack on discrete-log schemes that work in a prime-order subgroup, the kind of group exhibit 5 calls useful for real Diffie–Hellman; read it with the lab’s note that a deployed protocol also needs vetted parameters and checks on each peer’s public value.
- **Side channel in modular subtractions.** Colin D. Walter, Susan Thompson. Distinguishing Exponent Digits by Observing Modular Subtractions. Topics in Cryptology – CT-RSA 2001, 2001, pp. 192-207. [doi:10.1007/3-540-45353-9_15](https://doi.org/10.1007/3-540-45353-9_15). Tells exponent digits apart by observing the modular subtractions an exponentiation performs; exhibit 7’s REDC ends with such a subtraction whenever its candidate is too large, and the lab notes that its trace and timings establish no side-channel resistance.
- **Finite-field parameter specification.** D. Gillmor. Negotiated Finite Field Diffie-Hellman Ephemeral Parameters for Transport Layer Security (TLS). RFC 7919, 2016. [doi:10.17487/RFC7919](https://doi.org/10.17487/RFC7919). The existing Appendix A.1 reference for standardized finite-field groups; the lab’s small-number arithmetic remains separately scoped.

<!-- END GENERATED FURTHER READING -->

## Related demos

<!-- BEGIN GENERATED RELATED DEMOS -->

- [Educational RSA](https://systemslibrarian.github.io/crypto-lab-rsa-educational/)
- [RSA Forge](https://systemslibrarian.github.io/crypto-lab-rsa-forge/)
- [Prime Witness](https://systemslibrarian.github.io/crypto-lab-prime-witness/)
- [Log Forge](https://systemslibrarian.github.io/crypto-lab-log-forge/)
- [ElGamal Plain](https://systemslibrarian.github.io/crypto-lab-elgamal-plain/)
- [Residue Gate](https://systemslibrarian.github.io/crypto-lab-residue-gate/)
- [DH MITM](https://systemslibrarian.github.io/crypto-lab-diffie-hellman-mitm/)
- [AES Anatomy](https://systemslibrarian.github.io/crypto-lab-aes-anatomy/)

<!-- END GENERATED RELATED DEMOS -->

The page and these two lists share `src/reading.json` and `src/related.json`. Run `npm run reading:write` after editing either; the build runs `npm run reading:check`. [The verification record](docs/doi-verification.json) records bibliographic metadata and editions. Existing cryptographic code and dated research claims are unchanged.

---

*One of the browser demos in the [Crypto Lab](https://crypto-lab.systemslibrarian.dev/) suite.*

*"So whether you eat or drink or whatever you do, do it all for the glory of God." — 1 Corinthians 10:31*

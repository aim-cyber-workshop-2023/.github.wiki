This is a quick recap of the pages and projects I showed during the Lean demo:

* The [Lean FRO](https://lean-fro.org/)
* The [Lean community website](https://leanprover-community.github.io/)
  * [Maintainers](https://leanprover-community.github.io/teams/maintainers.html)
* The [Lean zulipchat](https://leanprover.zulipchat.com/)
* The [actual demo](https://live.lean-lang.org/#code=import%20Mathlib%0A%0Aopen%20Nat%0A%0Atheorem%20euclid%20%3A%20%E2%88%80%20n%20%3A%20%E2%84%95%2C%20%E2%88%83%20p%2C%20n%20%3C%20p%20%E2%88%A7%20p.Prime%20%3A%3D%20by%0A%20%20intro%20n%0A%20%20let%20N%20%3A%3D%20factorial%20n%20%2B%201%0A%20%20let%20p%20%3A%3D%20minFac%20N%20--%20found%20from%20https%3A%2F%2Fwww.moogle.ai%2Fsearch%2Fraw%3Fq%3DSmallest%2520prime%2520factor%2520of%2520a%2520natural%2520number%0A%20%20use%20p%0A%20%20have%20p_prime%20%3A%20p.Prime%20%3A%3D%20by%0A%20%20%20%20apply%20minFac_prime%20--%20found%20via%20%60apply%3F%60%0A%20%20%20%20simp_all%20only%20%5Bne_eq%2C%20add_left_eq_self%5D%20--%20suggested%20by%20%60hint%60%0A%20%20%20%20hint%0A%20%20constructor%0A%20%20%C2%B7%20by_contra!%20--%20like%20%60by_contra%60%20but%20cleans%20up%20afterwards%3A%0A%20%20%20%20observe%20%3A%20p%20%E2%88%A3%20factorial%20n%0A%20%20%20%20observe%20%3A%20p%20%E2%88%A3%20N%0A%20%20%20%20observe%20%3A%20p%20%E2%88%A3%201%0A%20%20%20%20observe%20%3A%20%C2%AC%20p%20%E2%88%A3%201%0A%20%20%20%20hint%0A%20%20%C2%B7%20hint)
* The Liquid Tensor Experiment
  * [Challenge](https://xenaproject.wordpress.com/2020/12/05/liquid-tensor-experiment/)
  * [Success!](https://xenaproject.wordpress.com/2021/06/05/half-a-year-of-the-liquid-tensor-experiment-amazing-developments/)
  * [Completion](https://leanprover-community.github.io/blog/posts/lte-final/)
* [Sphere eversion](https://leanprover-community.github.io/sphere-eversion/)
* [Polynomial Freiman-Ruzsa](https://teorth.github.io/pfr/)
  * [Blueprint](https://teorth.github.io/pfr/blueprint/)
  * [Dependency graph](https://teorth.github.io/pfr/blueprint/dep_graph_document.html)
  * Terry Tao's [blog post](https://terrytao.wordpress.com/tag/polynomial-freiman-ruzsa-conjecture/)
  * [Success!](https://leanprover.zulipchat.com/#narrow/stream/412902-Polynomial-Freiman-Ruzsa-conjecture/topic/Project.20completed!.20.20Thoughts.20and.20reflections.3F/near/405996596)
  * [Quanta article](https://www.quantamagazine.org/a-team-of-math-proves-a-critical-link-between-addition-and-sets-20231206/)
* [Fermat's Last Theorem](https://leanprover.zulipchat.com/#narrow/stream/113486-announce/topic/Formalising.20Fermat/near/394513901)
* Infoview interactivity:
  * [Rubik's cube widget](https://github.com/leanprover-community/ProofWidgets4/blob/main/ProofWidgets/Demos/Rubiks.lean)
  * [Commutative diagrams](https://github.com/leanprover-community/mathlib4/blob/master/test/CommDiag.lean) rendered via Penrose
  * [Paper proof](https://github.com/Paper-Proof/paperproof)

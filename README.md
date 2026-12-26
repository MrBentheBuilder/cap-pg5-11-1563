# A complete 1,563-point cap in PG(5,11)

I found this set on December 26, 2026 using a greedy search over unions of orbits, with help from AI tools. The coordinates establish **m₂(5,11) ≥ 1,563**. No three points are collinear, and adding any other point would create a collinear triple. This is what *complete* means. The maximum possible size remains a separate question.

## Verify the coordinates

Download both files and run this command in their directory with Python 3.8 or newer. The checker uses only the standard library.

```sh
python3 check_cap.py cap_pg511_1563.txt
```

On Windows, use `py -3` in place of `python3`. Check the counts and both **COMPLETE** and **CAP OK** in the output. The exit code alone does not certify completeness.

| Check | Result |
| --- | ---: |
| Distinct projective points | 1,563 |
| Secants | 1,220,703 |
| Collinear triples | 0 |
| Outside points on secants | 175,593 / 175,593 |
| All points covered, including cap points | 177,156 / 177,156 |

The SHA-256 of [the coordinate file](cap_pg511_1563.txt) with LF line endings is

```text
62bbdf8fe77cff3a380a0a7394fc263e996185593bab89aa6448ca9e3d95ca34
```

### Conventions and checks

Each row contains six integers from 0 to 10. A point of PG(5,11) is a one-dimensional subspace of the six-dimensional vector space over the field of integers modulo 11. Each row represents a nonzero vector scaled so its first nonzero coordinate is 1.

For each unordered pair of points p and q, [the checker](check_cap.py) normalizes p + tq for t = 1 through 10. These are the ten other points of their line. None belongs to the cap. The checker counts each potential triple once per pair, so its triple counter is three times the number of triples. With no triples, the 1,563 × 1,562 / 2 pairs give distinct secants.

The checker marks the cap points and all the other points on those secants. Together they cover all (11⁶ − 1) / 10 = 177,156 projective points. An independent check grouped cap points by line direction through each possible center. Every outside center had a repeated direction and every cap center had distinct directions to the other cap points.

### Orbit structure

The map below preserves the set. Apply it modulo 11 and normalize the result.

```text
(a,b,c,d,e,f) → (a,b,c,d+e+6f,e+f,f)
```

It partitions the set into 137 orbits of length 11 and 56 fixed points, giving 137 × 11 + 56 = 1,563. The files here verify the result independently of the search.

## Comparison and related work

Yves Edel and Jürgen Bierbrauer, [*Recursive constructions for large caps*](https://www.yvesedel.de/Papers/RCap.html), Bulletin of the Belgian Mathematical Society – Simon Stevin 6 (1999), 249–258, give a construction of size (q + 1)(q² + 3) in PG(5,q). See Theorem 14 in the [authors' PDF](https://www.yvesedel.de/Papers/RCap.pdf). At q = 11 that gives 12 × 124 = **1,488**. This cap has **75 more points**, a 5.04% increase over that construction.

XunDi Bai's December 2026 paper [*New large caps in PG(4,q) and PG(5,q)*](https://doi.org/10.5281/zenodo.25230375) describes searches over unions of orbits. The PG(5,q) results in that paper are 202 points for q = 5, 476 for q = 7 and 920 for q = 9.

I welcome references to earlier constructions above 1,488 in PG(5,11), independent checks, and larger examples.

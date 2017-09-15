# Recursive union and intersection operators

The recursive union and intersection operators are predefined, but could be defined in terms of `runion` and `rintersection`:

```
#infixa 5 ∪1
#infixa 5 ∪2
#infixa 5 ∪3
(∪1) = runion 1
(∪2) = runion 2
(∪3) = runion 3
# etc.
```

```
runion =
{n -> f -> g -> x∈Dm f ∪ Dm g -> ∈{f x, g x}           | n=1,
                              -> runion(n-1)(f x)(g x) | n>1
}
```

```
#infixa 6 ∩1
#infixa 6 ∩2
#infixa 6 ∩3
(∩1) = rintersection 1
(∩2) = rintersection 2
(∩3) = rintersection 3
# etc.
```

```
rintersection =
{n -> f -> g -> x∈Dm f ∩ Dm g -> ∈{f x} ∩ {g x}               | n=1,
                              -> rintersection(n-1)(f x)(g x) | n>1
}
```

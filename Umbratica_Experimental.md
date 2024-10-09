# Spell Changes

## Conjure Minor Elementals

**PhDave:**
> You conjure spirits from the Elemental Planes that flit around you in a 15-foot Emanation for the duration. Until the spell ends, any attack you make while using Wildshape or with a Spell Attack from a spell found on the Druid Spell List deals an extra 2d8 damage when you hit a creature in the Emanation. This damage is Acid, Cold, Fire, or Lightning (your choice when you make the attack).

The best case for a `Circle of the Moon` `Druid` (I don't see how anyone else would beat it, maybe need to have another look at the star-archer-something) is `Elelphant` which becomes available at `Level 12`. So calculations for levels 12-20 first, before looking at weaker ones (that might be problematic lower levels), as the assumption is that the scaling would mostly break it with higher levels' `Upcasting`. The setup `Turn` is 0 because it needs the `Action` to cast `Conjure Minor Elementals` and the `Bonus Action` to `Wild Shape` into `Elephant`. Every subsequent `Turn` is two `Tusk` `Attack` with `Attack Action` and a `Bonus Action` `Trample` (which is optimistic as it uses full `Movement`, accepts an `Opportunity Attack`, and requires the space for the charge allowing the `Trample`). The lines are `Character Level` and list of average damage bevor `AC` (100% hits).

### Circle of the Moon (Elephant), CME
```wl
(* CME, Wild Shape (Elephant), Attack *)
moondruid[level_]:=With[{ss=Min[Ceiling[level/2],9]},Join[{0},Table[2(2d[8]+6+(ss-6)2 2d[8])+(2d[10]+6+(ss-3)2 2d[8])+Piecewise[{{0,level<7},{d[8],level<15},{2d[8],level>=15}}],9]]];
Table[{level,moondruid[level]},{level,12,20,2}]
```

it is every second level as the `Upcasting` (max `Spell Slot`) changes every two levels. Once the new simulation tools with proper `toHit` and average enemy `AC` by character level are available more relevant numbers can be produced.
```txt
{
    {12., {0, 105.5, 105.5, 105.5, 105.5, 105.5, 105.5, 105.5, 105.5, 105.5}}, 
    {14., {0, 159.5, 159.5, 159.5, 159.5, 159.5, 159.5, 159.5, 159.5, 159.5}}, 
    {16., {0, 218, 218, 218, 218, 218, 218, 218, 218, 218}}, 
    {18., {0, 272, 272, 272, 272, 272, 272, 272, 272, 272}}, 
    {20., {0, 272, 272, 272, 272, 272, 272, 272, 272, 272}}
}
```

Those numbers I consider strong but healthy. At +5 `toHit` the higher levels will be reduced to much less than half often. And 100 damage for a `Level 9 Spell Slot` with setup `Turn` and the contingencies the `Elephant` needs is not to much. Additionally while this does not require magical items, it also cannot buffed. Any buff has to come externally, and few will work. As long as there is no stronger alternative I tend to believe this to be healthy numbers.


# Assumptions
- The `Adventuring Day` is in play. The majority of sequences between `Long Rest` has either 0 or 4+ resource consuming encounters, regularly having 4+ combat encounters before `Long Rest`.
# Choosing Teams Based on Skill Rank and Roles

## Skill Rank

Given a BattleTag, skill ranks can be looked up on lootbox.eu, owapi.net, or overwatchinfo.com. As a last resort, we can scrape playoverwatch.com (which is what I suspect the three former sites do anyway).

## Role

Players will specify their role (with an optional secondary role) upon registration, something like:

    !register mybattletag#1234 dps support

### Meta Breakdowns

Building teams around the 2,3,1 or possibly 2,2,2 metas is best. 3,0,3 is not something concerning at this point. Plus, for a pub tournament, its unlikely that we'd have enough supports to pull it off. ;)

## Balancing Teams

Take the average of all players' Skill Ranks. Then create a faux team with that average. Brute force the generation of teams and measure the sum of the teams' differences from the overall average. The set of teams with the least error wins. In the event that multiple sets have the same score, one is picked at random.

Might really need the Complete N-Way KK algorithm... That might allow for like 72-6 binning..?

## Questions

What to do with the left over people? I suspect they're just SOL. :(

#### Questions for Etheriia

Are people signing up independently, as a team, both, partial pre-made? *All independent*

Approximately how many people are expected to sign up? *Approximately 200*

Will there be skill brackets of any sort, gold and below, plat and above, for example? *No skill brackets, all in one pot.*

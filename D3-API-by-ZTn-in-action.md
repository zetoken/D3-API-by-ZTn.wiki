Declare some usefull namespaces of the API:
```csharp
using ZTn.BNet.BattleNet;
using ZTn.BNet.D3;
using ZTn.BNet.D3.Heroes;
using ZTn.BNet.D3.Items;
using ZTn.BNet.D3.Careers;
```

First create a BattleTag object:
```csharp
BattleTag battleTag = new BattleTag("MyTag#1234");
```

Next retrieve the career from this battle tag:
```csharp
Career career = Career.getCareerFromBattleTag(battleTag);
```

Now print some information from the career:
```csharp
// Global kills
Console.WriteLine("Kills: monsters={0} / elites={1} / hardcore monsters={2}", 
    career.kills.monsters, career.kills.elites, career.kills.hardcoreMonsters);
// Time played on monk
Console.WriteLine("Time played on Monk is {0}", career.timePlayed.monk);
```

List heroes:
```csharp
foreach (HeroSummary heroDigest in career.heroes)
{
    Console.WriteLine("Hero: {0} is a {1} level {2} + {3}",
        heroDigest.name, heroDigest.heroClass, heroDigest.level, heroDigest.paragonLevel);
    // Get more information by retrieving the full hero:
    Hero heroFull = heroDigest.getHeroFromBattleTag(battleTag);
    // Get information on the mainhand of this hero:
    Item mainHand = heroFull.items.mainhand.getFullItem;
    Console.WriteLine("Main hand: {0} does {1} damage", mainHand.name, mainhand.mainHand.dps.min);
}
```

And lot more to discover by playing with autocomplete in your editor.

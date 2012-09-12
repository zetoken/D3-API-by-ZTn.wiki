Declare some usefull namespaces of the API:

`
     using ZTn.BNet.BattleNet;
     using ZTn.BNet.D3;
     using ZTn.BNet.D3.Heroes;
     using ZTn.BNet.D3.Items;
     using ZTn.BNet.D3.Careers;
`

First create a BattleTag object:

`BattleTag battleTag = new BattleTag("MyTag#1234");`

Next retrieve the career from this battle tag:

`Career career = Career.getCareerFromBattleTag(battleTag);`


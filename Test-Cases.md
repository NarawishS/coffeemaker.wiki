|Test ID|Test Case|Description|Passed?|
|-------|---------|-----------|-------|
|TC1|testInitialInventory|test create Inventory|yes|
|TC2|testInitialRecipeBook|test create RecipeBook|yes|
|TC3|testRecipeBookSize|test array RecipeBook|no|
|TC4|testAddRecipe|test adding new Recipe|yes|
|TC5|testAddRecipeOver|test adding pass maximun amount of recipe(3)|no|
|TC6|testDeleteRecipeIndex|test delete recipe at existing index|yes|
|TC7|testDeleteRecipeNegativeIndex|test delete recipe at negative index|no|
|TC8|testDeleteRecipeOutOfBoundIndex|test delete at out of range index|no|
|TC9|testEditRecipeIndex|test edit recipe at existing index|no|
|TC10|testEditRecipeNegativeIndex|test edit recipe at negative index|no|
|TC11|testEditRecipeOutOfBoundIndex|test edit recipe at out of bound index|no|
|TC12|testAddInventoryStringValue|test add inventory in string value|yes|
|TC13|testAddInventoryPositiveInteger|test add inventory in possitive integer|no|
|TC14|testAddInventoryNegativeInteger|test add inventory in negative integer|no|
|TC15|testAddInventoryZero|test add inventory zero value|yes|
|TC16|testMakeCoffeeWithEnoughMoney|test make coffee with sufficient money|no|
|TC17|testMakeCoffeeWithNotEnoughMoney|test make coffee with in sufficient money|yes|
|TC18|testMakeCoffeeNegativeMoney|test make coffee with negative money|yes|
|TC19|testMakeCoffeeZeroMoney|test make coffee with no money|yes|
|TC20|testMakeCoffeeIndexNoRecipe|test make coffee at no recipe index|yes|
|TC21|testMakeCoffeeIndexOutOfBound|test make coffee at out of bound index|no|
|TC22|testMakeCoffeeInsufficientInventory|test make coffee with insufficient inventory|yes|
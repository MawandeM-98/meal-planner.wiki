<html>
<body>
<!--StartFragment--><h1 dir="ltr">🍽️ Chef Mawande’s Meal Planner: the wiki</h1>

<p dir="ltr">This wiki goes deeper than the <a href="https://github.com/MawandeM-98/meal-planner#readme">README</a>. The README covers <em>what</em> the project does and <em>how to run it</em>. This page covers <em>how the solution was reasoned out</em>, <em>why it was built this way</em>, and <em>how it is tested</em>.</p>

<p dir="ltr"><strong>On this page</strong></p>

<ol dir="ltr">
<li><a href="#the-problem-in-one-minute">The problem in one minute</a></li>
<li><a href="#a-worked-example">A worked example</a></li>
<li><a href="#decision-log">Decision log</a></li>
<li><a href="#the-five-plans-that-feed-12">The five plans that feed 12</a></li>
<li><a href="#api-reference">API reference</a></li>
<li><a href="#how-the-tests-work">How the tests work</a></li>
<li><a href="#frontend-notes">Frontend notes</a></li>
<li><a href="#responsible-use-of-ai">Responsible use of AI</a></li>
<li><a href="#ideas-for-later">Ideas for later</a></li>
</ol>

<hr>
<h2 dir="ltr">The problem in one minute</h2>

<p dir="ltr">There are six recipes and one shared pantry. Every dish takes ingredients away from the others, so the question is which dishes, and how many of each, feed the most people.</p>

<p dir="ltr">Two things make it more interesting than it looks:</p>

<ul dir="ltr">
<li><strong>Olives are scarce.</strong> There are only 2, and only Salad and Pizza use them. Those are the two dishes that feed the most people, so at most two of them can be cooked in total.</li>
<li><strong>Cheese runs out next.</strong> Pizza, Salad, Pasta and Burger all need it, and there are only 8.</li>
</ul>

<p dir="ltr" style="">Intuition only goes so far, though. The planner proves the answer by checking every combination.</p>

<hr style="">
<h2 dir="ltr" style="">A worked example</h2>

<p dir="ltr" style="">Here is one path through the search, to show what the code does.</p>

<ol dir="ltr" style="">
<li>Start with the full pantry. The recipes are tried in order: Burger, Pie, Sandwich, Pasta, Salad, Pizza.</li>
<li>For Burger, try 0 first, then move on to the other recipes with nothing taken.</li>
<li>Eventually the search comes back to Burger and tries 1: it takes 1 meat, 1 lettuce, 1 tomato, 1 cheese and 1 dough, then carries on to Pie with what is left.</li>
<li>This continues down to Pizza. When all six recipes have a count, the people fed are added up, for example 2 Sandwich + 1 Pasta + 2 Pizza = 2 + 2 + 8 = <strong>12</strong>.</li>
<li>If that beats the best plan so far, it is stored. If it ties, the one with fewer dishes wins.</li>
<li>The search then backs up. <strong>Every time it does, it hands the ingredients back to the pantry</strong> before trying the next count. Forgetting this step is the classic bug in this kind of search, and the test <code dir="ltr">NeverUsesMoreThanThePantryHolds</code> guards against it.</li>
</ol>

<hr style="">
<h2 dir="ltr" style="">Decision log</h2>

<div dir="ltr" style="">
Decision | Options considered | Chosen | Why
-- | -- | -- | --
How to find the best plan | Greedy, dynamic programming, solver library, exhaustive search | Exhaustive search | The pantry is tiny, so it runs instantly and is provably optimal. Greedy can waste the scarce olives. Dynamic programming and solvers add complexity this size doesn't need.
Which plan to show when several tie | First found, most dishes, fewest dishes, fewest ingredients | Fewest dishes | Least cooking for the same result. It also uses the fewest ingredients here (28 against 32 to 36).
Where the data lives | Database, config file, hardcoded class | A RecipeBook class | The brief gives fixed data, so anything heavier would be extra weight.
Backend structure | Layers, repositories, CQRS | Four folders and one static planner | The logic is one pure function. Extra layers would hide it.
Frontend structure | State library, routing, many components | One service and one component | The page shows one result from one endpoint.
Frontend styling | UI component library, plain CSS | Plain CSS | Full control of the look, and no extra dependency.

</div>

<p dir="ltr" style=""><strong>See a test fail on purpose.</strong> In <code dir="ltr">MealPlanner.cs</code>, change <code dir="ltr">dishes &lt; bestDishes</code> to <code dir="ltr">dishes &gt; bestDishes</code> and run the tests. <code dir="ltr">OnATieCooksTheFewestDishes</code> fails and reports a different number. Change it back and it passes again.</p>

<p dir="ltr" style=""><strong>What isn't tested:</strong> the Angular page. It only displays what the API returns, and the API's contract is covered by the endpoint tests.</p>

<hr style="">
<h2 dir="ltr" style="">Frontend notes</h2>

<ul dir="ltr" style="">
<li><strong>Design reference:</strong> a dark, moody restaurant website, with warm amber accents and a high-contrast serif for headlines (Bodoni Moda), set against a clean sans-serif for body text (Hanken Grotesk).</li>
<li><strong>The plates:</strong> each person fed is drawn as a small plate, coloured by the dish that feeds them. They appear one after another when the page loads. This is the only animation, and it is switched off for people who prefer reduced motion.</li>
<li><strong>The pantry:</strong> every unit of an ingredient is a small square, filled if used and outlined if left over. Counts are whole units, so squares show them more honestly than bars.</li>
<li><strong>Photos:</strong> dish photos live in <code dir="ltr">frontend/public/images/</code> and are found by dish name. If a photo is missing, the card shows a coloured plate instead of a broken image.</li>
<li><strong>Responsive:</strong> the layout works from phone width up. Cards stack, the pantry becomes one column, and the header wraps.</li>
<li><strong>Errors:</strong> if the API isn't running, the page says so, gives the command to start it, and offers a <strong>Try again</strong> button.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">Responsible use of AI</h2>

<p dir="ltr" style="">This project was built with AI assistance (Claude, by Anthropic), used deliberately and under human oversight.</p>

<p dir="ltr" style=""><strong>How the work went</strong></p>

<ol dir="ltr" style="">
<li>I described the problem and the result I wanted, and gave a reference image for the look.</li>
<li>AI drafted code, styling, tests and documentation, and explained its reasoning.</li>
<li>I set up the repository by hand, ran everything locally, and fixed the problems that came up.</li>
<li>I made the final decisions: the approach, which of the tied plans to show, the visual direction, the photos and the wording on the page.</li>
</ol>

<p dir="ltr" style=""><strong>Safeguards</strong></p>

<ul dir="ltr" style="">
<li>Generated code was run before it was committed.</li>
<li>The planner's behaviour is pinned down by automated tests, so it isn't trusted on sight.</li>
<li>No credentials, secrets or personal data are in the repository.</li></ul><!--EndFragment-->
</body>
</html>🍽️ Chef Mawande’s Meal Planner: the wiki

This wiki goes deeper than the [README](https://github.com/MawandeM-98/meal-planner#readme). The README covers what the project does and how to run it. This page covers how the solution was reasoned out, why it was built this way, and how it is tested.

On this page

[The problem in one minute](https://github.com/MawandeM-98/meal-planner/wiki/_new#the-problem-in-one-minute)
[A worked example](https://github.com/MawandeM-98/meal-planner/wiki/_new#a-worked-example)
[Decision log](https://github.com/MawandeM-98/meal-planner/wiki/_new#decision-log)
[The five plans that feed 12](https://github.com/MawandeM-98/meal-planner/wiki/_new#the-five-plans-that-feed-12)
[API reference](https://github.com/MawandeM-98/meal-planner/wiki/_new#api-reference)
[How the tests work](https://github.com/MawandeM-98/meal-planner/wiki/_new#how-the-tests-work)
[Frontend notes](https://github.com/MawandeM-98/meal-planner/wiki/_new#frontend-notes)
[Responsible use of AI](https://github.com/MawandeM-98/meal-planner/wiki/_new#responsible-use-of-ai)
[Ideas for later](https://github.com/MawandeM-98/meal-planner/wiki/_new#ideas-for-later)
The problem in one minute

There are six recipes and one shared pantry. Every dish takes ingredients away from the others, so the question is which dishes, and how many of each, feed the most people.

Two things make it more interesting than it looks:

Olives are scarce. There are only 2, and only Salad and Pizza use them. Those are the two dishes that feed the most people, so at most two of them can be cooked in total.
Cheese runs out next. Pizza, Salad, Pasta and Burger all need it, and there are only 8.

Intuition only goes so far, though. The planner proves the answer by checking every combination.

A worked example

Here is one path through the search, to show what the code does.

Start with the full pantry. The recipes are tried in order: Burger, Pie, Sandwich, Pasta, Salad, Pizza.
For Burger, try 0 first, then move on to the other recipes with nothing taken.
Eventually the search comes back to Burger and tries 1: it takes 1 meat, 1 lettuce, 1 tomato, 1 cheese and 1 dough, then carries on to Pie with what is left.
This continues down to Pizza. When all six recipes have a count, the people fed are added up, for example 2 Sandwich + 1 Pasta + 2 Pizza = 2 + 2 + 8 = 12.
If that beats the best plan so far, it is stored. If it ties, the one with fewer dishes wins.
The search then backs up. Every time it does, it hands the ingredients back to the pantry before trying the next count. Forgetting this step is the classic bug in this kind of search, and the test NeverUsesMoreThanThePantryHolds guards against it.
Decision log
Decision	Options considered	Chosen	Why
How to find the best plan	Greedy, dynamic programming, solver library, exhaustive search	Exhaustive search	The pantry is tiny, so it runs instantly and is provably optimal. Greedy can waste the scarce olives. Dynamic programming and solvers add complexity this size doesn't need.
Which plan to show when several tie	First found, most dishes, fewest dishes, fewest ingredients	Fewest dishes	Least cooking for the same result. It also uses the fewest ingredients here (28 against 32 to 36).
Where the data lives	Database, config file, hardcoded class	A RecipeBook class	The brief gives fixed data, so anything heavier would be extra weight.
Backend structure	Layers, repositories, CQRS	Four folders and one static planner	The logic is one pure function. Extra layers would hide it.
Frontend structure	State library, routing, many components	One service and one component	The page shows one result from one endpoint.
Frontend styling	UI component library, plain CSS	Plain CSS	Full control of the look, and no extra dependency.
The five plans that feed 12
Plan	What to cook	Dishes cooked	Ingredient units used
A ✅	2 Sandwich, 1 Pasta, 2 Pizza	5	28
B	2 Burger, 2 Sandwich, 2 Pizza	6	32
C	2 Pie, 1 Sandwich, 1 Pasta, 1 Salad, 1 Pizza	6	33
D	1 of every dish	6	34
E	1 Burger, 2 Pie, 1 Pasta, 1 Salad, 1 Pizza	6	36

Plan A is the one shown on the page. The page also says so in its footer: several combinations reached 12, and the one that uses the least resources was selected.

The tie-break in the code compares dishes cooked, not ingredient units. On this data they agree, but they are different rules, so the README says which one the code uses.

API reference
GET /api/meals

Returns the best plan for the built-in recipes and pantry. There are no parameters.

json
{
  "totalFed": 12,
  "dishes": [
    { "name": "Sandwich", "count": 2, "fed": 2 },
    { "name": "Pasta", "count": 1, "fed": 2 },
    { "name": "Pizza", "count": 2, "fed": 8 }
  ],
  "used":      { "Cucumber": 2, "Olives": 2, "Lettuce": 0, "Meat": 1, "Tomato": 5, "Cheese": 8, "Dough": 10 },
  "leftovers": { "Cucumber": 0, "Olives": 0, "Lettuce": 3, "Meat": 5, "Tomato": 1, "Cheese": 0, "Dough": 0 }
}
Field	Meaning
totalFed	Total people fed by the plan
dishes[].name	The dish
dishes[].count	How many portions of that dish to cook
dishes[].fed	People fed by that dish line (count times the dish's feeds)
used	Units of each ingredient the plan uses
leftovers	Units of each ingredient left in the pantry

The API allows requests from http://localhost:4200 (CORS), which is where the Angular page runs.

How the tests work

backend/Kitchen.Tests is a second .NET project whose only job is to run the code and check the answers. It never ships with the API.

What is inside

Kitchen.Tests.csproj pulls in xUnit (the framework that provides [Fact] and Assert), the .NET test host, and a reference to Kitchen.Api so the tests can call its code.
MealPlannerTests.cs holds the unit tests for the planner itself.
MealsEndpointTests.cs holds the endpoint tests, which start the real API in memory and call /api/meals.

What happens on dotnet test backend/Kitchen.Tests

Both projects are built.
xUnit finds every method marked [Fact].
Each one runs on its own, with a fresh copy of its class, so tests can't affect each other.
A test passes if it finishes without a failed Assert. A failure shows the expected and the actual value.

What each test protects

Test	What it proves
FeedsTwelvePeopleWithTheGivenIngredients	The headline answer is 12, so the search is truly optimal
OnATieCooksTheFewestDishes	Among the tied plans, the one with 5 dishes is chosen
DishesAddUpToTheTotal	The per-dish numbers shown on the page add up to the total
NeverUsesMoreThanThePantryHolds	No ingredient goes negative, so the "hand back" step works
FeedsNobodyWhenThePantryIsEmpty	Nothing to cook means 0 people fed, with no crash
GetMeals_ReturnsTheBestPlan	The real endpoint answers 200 and returns the 12-person plan
GetMeals_UsesTheFieldNamesTheFrontendReads	The JSON keeps the field names the Angular page reads

See a test fail on purpose. In MealPlanner.cs, change dishes < bestDishes to dishes > bestDishes and run the tests. OnATieCooksTheFewestDishes fails and reports a different number. Change it back and it passes again.

What isn't tested: the Angular page. It only displays what the API returns, and the API's contract is covered by the endpoint tests.

Frontend notes
Design reference: a dark, moody restaurant website, with warm amber accents and a high-contrast serif for headlines (Bodoni Moda), set against a clean sans-serif for body text (Hanken Grotesk).
The plates: each person fed is drawn as a small plate, coloured by the dish that feeds them. They appear one after another when the page loads. This is the only animation, and it is switched off for people who prefer reduced motion.
The pantry: every unit of an ingredient is a small square, filled if used and outlined if left over. Counts are whole units, so squares show them more honestly than bars.
Photos: dish photos live in frontend/public/images/ and are found by dish name. If a photo is missing, the card shows a coloured plate instead of a broken image.
Responsive: the layout works from phone width up. Cards stack, the pantry becomes one column, and the header wraps.
Errors: if the API isn't running, the page says so, gives the command to start it, and offers a Try again button.
Responsible use of AI

This project was built with AI assistance (Claude, by Anthropic), used deliberately and under human oversight.

How the work went

I described the problem and the result I wanted, and gave a reference image for the look.
AI drafted code, styling, tests and documentation, and explained its reasoning.
I set up the repository by hand, ran everything locally, and fixed the problems that came up.
I made the final decisions: the approach, which of the tied plans to show, the visual direction, the photos and the wording on the page.

Safeguards

Generated code was run before it was committed.
The planner's behaviour is pinned down by automated tests, so it isn't trusted on sight.
No credentials, secrets or personal data are in the repository.
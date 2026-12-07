# Forecast Meal: Designing Around Weather and Food

Ken Pao  
MM-621: Interaction Design Studio II  
Final reflection paper · November 2026

![QR code to visit the Forecast Meal project website](p3_qr.png){ width=1in }

*Scan to visit Forecast Meal.*

[Forecast Meal project website](https://kpao2020.github.io/MM-621/projects/p3/)  
[Source code repository](https://github.com/kpao2020/MM-621/tree/main/projects/p3)

## Abstract

Forecast Meal is a simple, mobile-first prototype that uses a local weather forecast and selected food preferences to suggest one meal. Its development began with Basket Buddy, a grocery-price experiment, but research and feedback exposed limitations in the available data and in the original shopping interaction. This paper reflects on that change of direction, the influence of my earlier projects, and the opportunities and challenges of designing with AI. The experience taught me to test assumptions early, treat generated results critically, and make uncertainty visible to users.

![Forecast Meal mood board showing the visual direction for the project.](../../assets/images/p3_moodboard.png){ width=6.2in }

*Figure 1. Forecast Meal mood board. AI-generated image created for the project.*

## Project and Intended Audience

Forecast Meal moves from a local forecast to a meal that users can review and adjust. My proposal identified college students who cook at home and want simple, healthy recipes as the target audience. I kept that focus, but I did not conduct structured usability sessions with students. The audience is therefore a design intention, not a group whose needs I have validated.

Informal testing provided feedback that led to changes beyond my original design choices. I thank the people who helped in the Special Thanks section.

## From Earlier Projects to Forecast Meal

In [Project 1, Space Travel](https://kpao2020.github.io/MM-621/projects/p1/index.html), I used p5.js and Matter.js to build a simple game in which players collect stars, land on planets, and avoid hazards. User feedback led me to replace a timer with a health bar, add visual effects, change the scoring and damage systems, and increase the difficulty. That process showed me how feedback and visible consequences can clarify an interaction. It also taught me to divide a growing program into smaller files, which helped me manage this project more effectively.

[Project 2, Spooky Weather](https://kpao2020.github.io/MM-621/projects/p2/index.html) turned National Weather Service observations into an interactive dashboard. I applied my experience with APIs to retrieve weather data, convert measurements into familiar units, and present changing information through p5.js. Forecast Meal builds on that work by using a forecast rather than current station observations to inform an everyday decision: what to cook.¹

## Research and a Change in Direction

My initial concept, Basket Buddy, explored whether community-reported grocery prices could help users assemble a practical meal. In a 50-mile Open Prices snapshot around Hayward, I found 42,342 observations, but only 3,904 were from the previous 30 days. Expanding the radius to 300 miles added only three recent observations.² Older prices could mislead, and matching an ingredient to a retail package could suggest buying a full bottle of soy sauce for one meal.

The instructor and associate professor also questioned the search area, the lack of dietary and cuisine choices, and the possibility of sending users to multiple stores. Their feedback showed me that I had focused on price matching before establishing a convenient cooking experience. I pivoted to Forecast Meal: one forecast-informed recipe with preference controls, substitutions, and nutrition estimates. Reviewing Eat AI and Mealime showed me that related products already exist.³ I framed my work as a focused class experiment, not a claim to invent weather-based meal planning.

## Changes From the Proposal

The app includes six preset cities or user-authorized location, meal preferences, instructions, serving controls, substitutions, and nutrition estimates. As the design developed, I added custom ingredient exclusions and allowed batch substitutions. I also changed validation to show a recipe with a warning when a possible preference mismatch needs review. I spent many hours over several days troubleshooting Cloudflare Turnstile, but its verification challenge continued to fail in Chrome. The problem appeared to involve the vendor’s verification service in that browser, although I could not confirm the cause. With limited time remaining, I removed the planned challenge and focused on keeping the core meal experience useful. I still need to evaluate whether students find the app useful, how accurate its nutrition estimates are, and how reliably it performs at scale.

## Designing the Interaction

The interaction moves from choosing a location and reviewing the forecast to setting preferences, reviewing a recipe, and adjusting ingredients (figure 2). The interface keeps the forecast, preferences, recipe, instructions, and nutrition together. p5.js supplies the decorative forecast and dish drawings and category icons, while HTML presents the recipe and controls as readable text.⁴ The labeled choices act as signifiers and constraints, and status messages provide feedback—ideas I connect to Don Norman's design principles.⁵ I also added sugar to the avoid list after noticing it was missing. These controls narrow the AI request but cannot guarantee that every generated recipe meets a user's needs.

![Five-step Forecast Meal flow: choose a place, check the forecast, set preferences, review a meal, and adjust it.](figures/forecast-meal-flow.svg){ width=6.2in }

*Figure 2. The five-step interaction moves from location and forecast to a recipe the user can adjust.*

The visual direction also connects weather and food: the concept image in figure 3 brings a meal and rainy weather together. It illustrates the idea rather than the app itself.

![AI-generated editorial image of a pasta meal beside a rain-speckled window. This illustrates the project concept and is not a screenshot or app-generated recipe.](figures/forecast-meal-editorial-image.png){ width=6.2in }

*Figure 3. AI-generated editorial concept image for Forecast Meal. It is illustrative; the app does not generate or display this photograph.*

## Building and Learning With AI

A recipe-validation bug clarified the importance of useful feedback. At first, a possible dietary mismatch could hide the entire recipe. I changed the design to show a renderable recipe, highlight possible mismatches, and explain the warning. Nutrition values are AI-generated estimates informed by USDA FoodData Central, not calculations from each ingredient; the interface labels them as potentially inaccurate and for reference only.⁶

I used AI for research, proposal drafting, coding, and debugging, while retaining responsibility for the concept and design decisions. For example, I asked AI to help change recipe validation so users could review a possible mismatch instead of losing the whole recipe, then reviewed the result against that goal. It helped me build complex features faster, but generated code and explanations still needed review. The first AI recipe generator had output and validation problems. After changing validation to show reviewable warnings, I tested a different AI model, but an initial test returned no usable recipe. That result reminded me that changing models alone does not prove the experience has improved. These experiences taught me to test generated output and reconsider features that interfere with the core interaction.

## Reflection and Next Steps

Local and live checks helped me find problems that were not obvious from code alone, but they do not show whether students find the app useful or whether recipes are consistently suitable. I want to strengthen my skills in usability testing, debugging external services, evaluating AI output against dietary requirements, and calculating nutrition more reliably.

The course taught me to use prototypes to investigate questions, test assumptions early, and seek feedback before adding features. I will carry that iterative approach into future work.

## Special Thanks

I would like to thank the following people for their feedback and support:

- Ian Pollock — emphasizing a clear goal and convenience for users.
- Tyler Stannard — suggesting cuisine choices and recipe changes, and questioning outdated prices.
- Chole — suggesting text input for exclusions and improvements to the ingredient order.
- Sy — suggesting ingredient icons and asking why swaps were limited to one.
- Bill — suggesting the use of ingredients already in the refrigerator.
- Sandy — asking why the app sometimes returns the same recipe.
- Polly — asking whether the app could suggest local restaurant orders.
- Rain — identifying excessive scrolling and unreliable price data.

## Notes

1. National Weather Service, “API Web Service,” accessed November 24, 2026, <https://www.weather.gov/documentation/services-web-api>.
2. Ken Pao, “Open Prices Hayward 50-Mile Analysis,” project research, accessed November 24, 2026, <https://github.com/kpao2020/MM-621/blob/main/projects/p3/open-prices-hayward-50mi-analysis.md>; Ken Pao, “Open Prices Radius Expansion Analysis,” project research, accessed November 24, 2026, <https://github.com/kpao2020/MM-621/blob/main/projects/p3/open-prices-radius-expansion-analysis-2026-11-10.md>; Open Food Facts, “Open Prices,” accessed November 24, 2026, <https://prices.openfoodfacts.org/>.
3. Apple, “Eat AI: Weather Meal Planner,” App Store, accessed November 24, 2026, <https://apps.apple.com/us/app/eat-ai-weather-meal-planner/id6767874649>; Mealime, “Mealime,” accessed November 24, 2026, <https://www.mealime.com/>.
4. Processing Foundation, “p5.js Reference,” accessed November 24, 2026, <https://p5js.org/reference/>.
5. Donald A. Norman, *The Design of Everyday Things*, revised and expanded ed. (New York: Basic Books, 2013), <https://www.hachettebookgroup.com/titles/don-norman/the-design-of-everyday-things/9780465050659/>.
6. U.S. Department of Agriculture, “FoodData Central,” accessed November 24, 2026, <https://fdc.nal.usda.gov/>.

## Bibliography

Apple. “Eat AI: Weather Meal Planner.” App Store. Accessed November 24, 2026. <https://apps.apple.com/us/app/eat-ai-weather-meal-planner/id6767874649>.

Mealime. “Mealime.” Accessed November 24, 2026. <https://www.mealime.com/>.

National Weather Service. “API Web Service.” Accessed November 24, 2026. <https://www.weather.gov/documentation/services-web-api>.

Norman, Donald A. *The Design of Everyday Things*. Revised and expanded edition. New York: Basic Books, 2013. <https://www.hachettebookgroup.com/titles/don-norman/the-design-of-everyday-things/9780465050659/>.

Open Food Facts. “Open Prices.” Accessed November 24, 2026. <https://prices.openfoodfacts.org/>. Data available under the Open Database License: <https://opendatacommons.org/licenses/odbl/1-0/>.

Pao, Ken. “Open Prices Hayward 50-Mile Analysis.” Project research. Accessed November 24, 2026. <https://github.com/kpao2020/MM-621/blob/main/projects/p3/open-prices-hayward-50mi-analysis.md>.

Pao, Ken. “Open Prices Radius Expansion Analysis.” Project research. Accessed November 24, 2026. <https://github.com/kpao2020/MM-621/blob/main/projects/p3/open-prices-radius-expansion-analysis-2026-11-10.md>.

Processing Foundation. “p5.js Reference.” Accessed November 24, 2026. <https://p5js.org/reference/>.

U.S. Department of Agriculture. “FoodData Central.” Accessed November 24, 2026. <https://fdc.nal.usda.gov/>.

# kickstarter-projects-analysis
This project is dedicated to analyzing fundraising for projects on Kickstarter to determine the strategies to maximize the probability of success. The dataset for this project is publicly available on [Maven Analytics](https://mavenanalytics.io/data-playground/kickstarter-projects) and was sourced directly from Kickstarter.

Before starting the analysis, I first checked the numerical columns for outliers and categorical and text data for anomalies, then dropped the duplicates that were present. Then, I converted the columns "Launched" and "Deadline" to the datetime64 format, as it is more convenient for working with dates. Finally, I removed capitalization from all column names and transferred the cleaned dataset into a local SQLite database for querying and analysis.

After conducting the EDA, these are the main insights we've discovered above projects on Kickstarter:
- On average, the most money is pledged to graphic design projects, software, puzzles, and comics.
  - These project types also have the highest average number of supporters.
- Even though most projects request an average of 45863 USD, only 9121 USD are ultimately pledged by the community.
- The most successful project categories (by success rate) are Dance, Theater, Comics, Music, and Art (62% , 60%, 54%, 49%, and 41% respectively).
- The three projects with the highest pledged-to-goal ratios are Exploding Kittens (878), "The World's Best Travel Jacket With 15 Features" (459) and Fidget Cube (431).
- In 2011, there were more successful projects than failed ones.
- On average, Japanese backers invested more money into failed projects than successful ones.
  - This is likely because most projects coming from Japan are Tabletop games, which are low in demand due to the Japanese work culture.
 
**Practical steps:**
- If one aims to maximize the probability of success on Kickstarter, one should launch a project in Dance, Theater, Comics, Music, and Art.
- You're more likely to be supported by community members if your project is a praphic design, software, puzzle, or comic.

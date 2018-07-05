# Backend Engineer Test

Thank you for taking the time to complete on this test.

The test consists of two parts:
* A coding test
* A few technical questions

Deliverables:
* CT-Assets-Backend-{name surname}.ZIP (code and database export)
* CT-Answers.txt

# Coding Test

You will be working with three public datasets:
* [List of UNESCO World Heritage Sites](https://raw.githubusercontent.com/tadej/recruitment-tests/master/datasets/unesco-world-heritage-sites.xml) (XML)
* [A list of first names](https://raw.githubusercontent.com/tadej/recruitment-tests/master/datasets/first-names.txt) (TXT)
* [A list of last names](https://raw.githubusercontent.com/tadej/recruitment-tests/master/datasets/last-names.txt) (TXT)

## Database

1. Import the list of UNESCO sites (at minimum site name ("site"), latitude and longitude).
2. Create a list of randomly generated personal names ("Name Surname" pairs). They should be as diverse as possible (e.g. don't let all names start with "A") and the names should not repeat. These will be our tourist agents.
3. Assign each of the UNESCO sites a unique tourist agent.

## Website

Create a website where the user can type in a location (e.g. _Betnavska cesta 120, Maribor, Slovenia_) and get a list of 5 closest UNESCO sites with their corresponding tourist agent.

_Hint 1: you can use the Google Maps API to get the coordinates or the typed in location_

_Hint 2: typing in just the coordinates (not the location) is also acceptable (but not preferred)_

## Technology

You can use whatever web technologies and databases you feel comfortable with. But please keep in mind that we cannot spend much time setting up environments, so if your code is something other than Node.js or PHP and the database MySQL or PostgreSQL, please provide a link where we can test your solution.

_This page was inspired by https://github.com/justeat/JustEat.RecruitmentTest._
# Issue [#2623](https://github.com/faker-js/faker/issues/2623) (Add option to exclude emoji)

## Description and Requirements

Add an option to exclude emojis in faker.person.bio(), which is a function that returns a random short biography (i.e. “grad, business owner, photographer 🧵”, “mathematics支持者🪦”, “birdcage junkie, educator 🩸”. 

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-description1.png)
![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-description2.png)

## Design of the fix

Add a Bio options setting that would allow the user to select the type of bio pattern to be generated. “emoji” for a bio with two to three words and an emoji at the end or “text” for a bio with the same configuration but the final emoji is removed. Allowing for future additions of new patterns styles (i.e. pattern with ascii emojis).

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-currentflow.png)

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-desiredflow.png)

## Source code files

* src\modules\person\index.ts - bio function
* src\definitions\person.ts - person definition file
* src\locales\*\person\bio_pattern.ts - bio pattern configuration file

*Specific locale folder (can have different configuration options)

## Fix source code

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-fix1.png)

Person\index.ts - bio function modification to add an option parameter

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-fix2.png)

Possible BioTypes

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-fix3.png)

Person definition file modified to accept a BioType.

![](https://raw.githubusercontent.com/faker-js/faker/376bab511f9a8f6e8b209502c6fd4448837caff0/imgs/2623-fix4.png)

Example of a person\bio_pattern.ts configuration file modified to contain different types of configurations.

## Submit the fix

The submitted pull request can be found here: https://github.com/faker-js/faker/pull/2851

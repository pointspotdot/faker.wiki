# Issue [#1203](https://github.com/faker-js/faker/issues/1203) (Add Min/Max length for faker.name.fullName and faker.name.lastName)

## Description and Requirements

Certain scenarios may call for limitations, such as restricting the maximum and minimum length of a user's full name or last name. While workarounds exist, such as filtering names to fit specified criteria, the ability to define these constraints upfront would greatly enhance user convenience.

## Design of the fix

There were several ways to fix this issue, but after studying the code for a while, the easiest ways was to put two optional fields (minLength and maxLength), that the user can define when asking for the names to be generated, and thus getting names that match the defined lengths.

![](https://raw.githubusercontent.com/faker-js/faker/ce4edf9d088dcdd33809b25e8571a7091b17b393/imgs/1203-currentflow.png)

![](https://raw.githubusercontent.com/faker-js/faker/ce4edf9d088dcdd33809b25e8571a7091b17b393/imgs/1203-desiredflow.png)

## Source code files

The source code files affected by this fix are:
* src/modules/helpers/index.ts
* src/modules/person/index.ts

## Fix source code

* src/modules/helpers/index.ts

![](https://raw.githubusercontent.com/faker-js/faker/ce4edf9d088dcdd33809b25e8571a7091b17b393/imgs/1203-fix1.png)

Adding the two variables to the helper function

![](https://raw.githubusercontent.com/faker-js/faker/ce4edf9d088dcdd33809b25e8571a7091b17b393/imgs/1203-fix2.png)

Adding the logic that uses the new variables, ensuring that the other cases aren’t affected.

* src/modules/person/index.ts

![](https://raw.githubusercontent.com/faker-js/faker/ce4edf9d088dcdd33809b25e8571a7091b17b393/imgs/1203-fix3.png)

Added the variables to the functions to address the request itself. The functions affected in this case where:
* firstName
* lastName
* middleName
* fullName

## Submit the fix

After testing local testing and running the pnpm run preflight command as requested before creating a Pull Request, the Pull Request was created in our fork of the original repository. It can be found [here](https://github.com/pointspotdot/faker/pull/1).

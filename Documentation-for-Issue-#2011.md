# Issue [#2011](https://github.com/faker-js/faker/issues/2011) (Add method to generate a full address)

## Description and Requirements

In FakerJs to create a full address we need to instantiate some variables like street, city, zip code, state and country.

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-description1.png)

This sometime took us time and add a lot of lines in factories inside the project. The idea here is to create a new method who will be able to gives a full address.

## Design of the fix

The fullAddress() method is a function used to concatenate different parts of an address to create a complete and well-formatted address. It's commonly employed in applications where addresses need to be generated dynamically, such as in shipping systems, online forms, or medical services.

This method takes in the individual components of an address—street, city, state (or province), postal or ZIP code, and country—and combines them into a single string, properly formatted with appropriate delimiters (such as commas and spaces) for readability and usability.

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-desiredflow.png)

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-currentflow.png)

## Source code files

* src\definitions - location.ts
* src\locales\*\location - full_address.ts
* src\modules\location - index.ts

## Fix source code

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-fix1.png)

Location\index.ts - implementation of the fullAddress function.

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-fix2.png)

Example of a full address pattern configuration file for the en locale.

![](https://raw.githubusercontent.com/faker-js/faker/965a045d42d9f84252116e538878849cdb1e10fc/imgs/2011-fix3.png)

Full address added to the location definitions file.

## Submit the fix

The submitted pull request can be found [here.](https://github.com/pointspotdot/faker/pull/3).
And was updated [here](https://github.com/pointspotdot/faker/pull/4). 

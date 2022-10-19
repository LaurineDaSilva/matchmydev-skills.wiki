# The Architecture of the Skills service

The Skills service will have a multitier architecture.

## The Composition of Skill's Three-tier Architecture

![three-tier-architecture](https://user-images.githubusercontent.com/107263089/196725851-cc81420d-f9e7-4cb5-a308-513ba2c068c6.jpg)

### Presentation Tier

The presentation tier is the **user interface**. It displays information to the user and collects information from the user, which it communicates to the other tiers.

### Logic Tier

Also known as the application tier or the middle tier, the logic tier controls the service's functionalities. It deals with logical decisions, evaluations and calculations.
This is where **data is processed.**

### Data Tier

The data tier is where **information is stored and retrieved**.
---
title: Basic Concepts
layout: default
nav_order: 4
---
##  Basic Concept Definitions 

|                                                                                              |                  |
|----------------------------------------------------------------------------------------------|------------------|
| "_It's possible to be both clear and precise, just not at the same time_"                    | Niels Bohr       |
| "_Everything is vague to a degree you do not realize till you have tried to make it precise._" | Bertrand Russell |

The points of the quotes being that...
- Everyday words and ideas seem clear to us only because we use them loosely.
- The moment you try to define a concept or a word with absolute scientific precision, you realize how fuzzy and "vague" the boundaries of human thought actually are.

Both of these points are worth bearing in mind when reading this "_Basic Concept Definitions_" section because, unfortunately, what a word means is generally dependent on the context in which the word is being used.

Academia has a need to be precise when presenting theories with a tendency to argue over exact definitions of individual words because Academics are trying to prove or disprove a theory or arguing over some fine nuance in differing opinions. 

Communication with non-academics, On the other hand, tends to use words with a much looser definition that is generally understood but not precisely defined.

For example, "Capitalism" is widely used in conversations without bothering to define what exactly is meant by that word.
In most cases, it normally means "Corporate Capitalism" which is a particular kind of Capitalism distinct from variations such as "State Capitalism" or "Cooperative Capitalism".

Another example of this would be "_Democracy_" is a means of electing people to manage a Society but there are many, many different ways that Democracy has been implemented in different kinds of Society.

There are many other cases where we use a single word concept (an "_Umbrella Term_") to describe some general concept with no single universally agreed definition.
In nearly all cases, it is generally used to group together concepts that share common characteristics.

Where there are significant variations of a core concept that I think should be highlighted then I include them, normally in a "Types of ..." section, but almost certainly will not include a detailed and precise definition of what the each variation means.

Concepts also tend to evolve over time so that what the term meant when it was originally coined (in some cases centuries ago) is not necessarily what it means nowadays. "_Money_" is an example of this.

Finally, many of these terms are inter-related so the definition may contextually change depending on the definition of some other term.

This leads to complicated set of inter-related concepts (we used to call these Concept Maps when I did Information Modelling for a living), represented as a set of objects (the concepts) and the relationships (lines) between them such as...

```mermaid
classDiagram
    class Society
    class Person
    class BeneficialService["Beneficial Service"]
    class GoverningBody["Governing Body"]
    class Constitution
    class RegulatorySystem["Regulatory System"]
    class SocialRole["Social Role"]
    class Market

    Person <|-- Visitor
    Person <|-- Member

    Society <-- Member : is a member of
    Society *-- GoverningBody : managed by
    Society *-- BeneficialService : provides
    Society *-- Constitution : has
    Society *-- Market : provides
    Society *-- RegulatorySystem

    Person <-- SocialRole : filled by
    SocialRole --> Society
    Citizen --> GoverningBody : serves on
    Market <|-- SpotMarket
    Market <|-- FuturesMarket
    Market <|-- OpenMarket
    Market <|-- ClosedMarket
    Market <|-- InternalMarket
    OnDemandService <|-- BeneficialService
    UniversalService <|-- BeneficialService
    Society --> InternalMarket : controls     
    OnDemandService --> InternalMarket
```

These kind of Concept Maps very quickly become unreadable as the number of terms and relationships between those terms increases.
The above diagram is already approaching unreadable.
Consequently, in order to break this down into easier to consume chunks, I'm taking a "**Domain Decomposition**" approach with separate sections for each "**General Term**" (or Domain) and defining significant variations pertinent to this work within each General Term section.

```mermaid
mindmap
    Concepts
        "Economic Concepts"
            "What Is An Economy"
            "What Is A Market"
            "What Is Money"
            "What Is Wealth"
            "What Is Economical Production"
                "Factors of Production"
                "What Is Capitalism"
                    "Types of Capitalism"
                "What Is Socialism"
            "What Is Work"
        "Political Concepts"
            "What Is A Society"
                "What Is Post Work Society"
            "What Is Government"
            "What Is Democracy"
            "What Is Libertarianism"
```

Finally, in some cases, I'm also including some history of a term where I think it's important to explain how we get from the original definition to either the agreed present day definition or the specific definition that I'm using.
This leads to a less formal but hopefully more understandable explanation of what a term originally meant and what that same term generally means nowadays. 

I also use a lot of references to Wikipedia pages because Wikipedia is a great start point for anyone that wants to read more detail on a particular topic and contains many cross-references and external links that provide additional information.
In the [Wikipedia Links](../Appendices/WikipediaKnowledgeArticles) page I've included a consolidated list of references that provide a more formal definition of some concept or topic.


# CS 230 – Software Design Reflection
### Project: *Draw It or Lose It*
**Author:** Michael Gresh
**Date:** October 24, 2025


## 1. Client Summary and Software Requirements

The client for this project was The Gaming Room, a company that developed the Android game *Draw It or Lose It*. They requested a web-based, cross-platform version of the game to expand accessibility for both desktop and mobile users.

The new version required:
- Support for multiple teams and multiple players per game.
- Enforcement of unique game and team names.
- A rule ensuring only one instance of the game exists in memory at any time.
- Development in Java, following object-oriented programming principles.
- Implementation of Singleton and Iterator design patterns for entity management and scalability.
- A web-based architecture that supports distributed environments and future cloud expansion.


## 2. What I Did Well

I excelled at maintaining technical clarity and structure throughout the design document. Each section clearly outlined how the software’s design aligned with both the client’s requirements and best practices in OOP.

The Domain Model and explanation of design patterns effectively showed how inheritance, encapsulation, and abstraction worked together to achieve scalability, reusability, and performance efficiency.


## 3. How the Document Helped in Development

Working through the design document provided a solid roadmap before writing any code. It clarified how the classes would interact, how data would be managed, and how the Singleton pattern would enforce a single instance of the GameService.

This upfront planning eliminated ambiguity and made implementation faster, more consistent, and easier to debug. The document acted as both a technical guide and a communication tool, ensuring every design choice had a clear purpose.


## 4. What I Would Revise

If I were to revise one part of the document, it would be the System Architecture View section. Although not required for this project, expanding it to include a visual diagram of the client-server-database relationship would make the document more informative and accessible.

Future improvements could include:
- A logical topology diagram showing the flow between tiers.
- Deployment visuals illustrating RESTful API interactions.
- Cloud-scaling models for redundancy and load balancing.

These enhancements would help both technical and non-technical readers understand how the system functions at a high level.


## 5. Interpreting and Implementing User Needs

I interpreted the user’s needs by focusing on the core functional and experiential goals of The Gaming Room’s players. That meant prioritizing:

- Cross-platform compatibility, so users could play anywhere.
- Performance and memory efficiency to ensure smooth gameplay.
- OOP principles and design patterns for consistency and scalability.

It’s crucial to consider user needs early because software that fails to align with user behavior or expectations will ultimately fail to engage or scale.
User-centered design keeps the product usable, maintainable, and enjoyable for years to come.


## 6. Approach to Software Design

My approach relied on Object-Oriented Analysis and Design principles.
I began by identifying entities (i.e. Game, Team, Player) and their relationships, then designed around their responsibilities and constraints.

Key techniques included:
- UML diagrams to visualize class relationships.
- Singleton and Iterator design patterns for structure and control.
- Iterative refinement, allowing feedback-driven evolution of the design.
- Modularity and encapsulation, to keep the code base clean and extensible.

In future projects, I’ll continue using these strategies to build software that’s scalable, and user-centered.


### End of Document
**Version:** 1.0
**Date:** October 24, 2025

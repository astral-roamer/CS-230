# CS-230

repository for CS 230 class with Professor Moscon

**Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?**

The Gaming Room was seeking to expand its existing Android game, Draw It or Lose It, into a web-based application that could be accessed across multiple operating platforms. The application needed to support multiple simultaneous game instances, each containing teams and players, while maintaining unique identifiers and preventing duplicate game and team names. The application also needed to maintain its existing gameplay functionality while providing a secure and consistent experience regardless of the operating platform being used.

**What did you do particularly well in developing this documentation?**

I think one of the things I did particularly well was connecting my technical recommendations to the client's specific requirements. Rather than simply identifying the advantages and disadvantages of each operating platform, I considered how those differences would impact the development, performance, maintenance, and scalability of the application. I was also able to maintain consistency throughout the document as additional sections were completed.

**What about the process of working through a design document did you find helpful when developing the code?**

Working through the software design document helped me better understand how the different components of the application needed to interact. I found the UML class diagram particularly helpful because it allowed me to visualize the relationships between classes and identify opportunities to reduce duplicated code through inheritance. Having clearly defined requirements also provided a reference when implementing the Singleton and Iterator design patterns to support centralized game management and prevent duplicate entries.

**If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?**

If I could revise one portion of my software design document, I would expand upon the system architecture. Although a detailed system architecture diagram was not required for this project, I think including one would help visualize how the clients, application servers, database, and storage systems would interact. I would also use the diagram to identify potential points of failure and demonstrate how the architecture could accommodate future expansion.

**How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?**

I approached the client's requirements by considering both the technical functionality of the application and the experience of the individuals using it. For example, the requirement for images to be fully rendered within 30 seconds influenced my recommendations regarding memory management, image preloading, and network performance. The requirement to support multiple operating platforms also influenced my recommendation to use a centralized Linux server with a browser-based client interface.

Considering the user's needs is important because an application can function correctly from a technical standpoint and still fail to accomplish what the people using it actually need. Understanding how an application will be used helps developers make more informed decisions throughout the design and development process.

**How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?**

My approach to designing software involves understanding the problem before deciding how to solve it. I prefer breaking larger requirements into smaller, more manageable components and identifying how those components need to interact. Throughout this project, I used object-oriented programming principles, UML modeling, design patterns, and comparative platform analysis to support my design decisions.

In future projects, I would continue using these techniques while incorporating more detailed architectural diagrams, earlier performance testing, and additional consideration of potential security vulnerabilities. I would also continue treating software design documentation as something that evolves throughout development rather than something that is completed once at the beginning of a project. This would help ensure that the documentation remains relevant as the application and its requirements change.

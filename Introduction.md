DataHub is an open-source metadata platform for the modern data stack. Read about the architectures of different metadata systems and why DataHub excels [here](https://engineering.linkedin.com/blog/2020/datahub-popular-metadata-architectures-explained). Also read our [LinkedIn Engineering blog post](https://engineering.linkedin.com/blog/2019/data-hub), check out our [Strata presentation](https://speakerdeck.com/shirshanka/the-evolution-of-metadata-linkedins-journey-strata-nyc-2019) and watch our [Crunch Conference Talk](https://www.youtube.com/watch?v=OB-O0Y6OYDE). You should also visit [DataHub Architecture](https://github.com/datahub-project/datahub/blob/master/docs/architecture/architecture.md) to get a better understanding of how DataHub is implemented.Twitter Stream API is 


Twitter Stream API is a Stream Analytic solution for collection of Twitter data via Stream API exposed by Twitter using Python Module i.e. Tweepy.

The following describe **high level requirements** for this application:
* **Consumes** Twitter Stream API for a specified amount of time
* **Collection** of tweets in form of
    * Raw Data File
    * Cleaned Data File
    * Aggregated Mentions as per configuration
* **Refine** data collected from Stream with lookup capability for given attributes e.g. users, mentions, hashtags etc.
* **Log** all exceptions and failures for analysis

Read the methodology page for step-by-step phases of development along with their estimated timeline.

Feel free to provide your feedback on the project. 

Thanks for visiting this repository.
This is the Python SDK for accessing the Adobe Experience Platform. If Python does not suite your needs, there is a Java SDK [here](https://github.com/adamqure/experience-cloud-etl-java-sdk).

The purpose of this SDK is to enable users to easily create and upload batches to datasets in the Adobe Experience Platform, and receive useful and timely reporting on said batch uploads.

To this end, the SDK has functionality for creating authentication tokens, finding datasets assigned to a specific user, creating batches, uploading batches, and reporting on batch status.

All functions inside this SDK are synchronous, and have been tested as such. Use in asynchronous flows with caution.

The rest of this wiki has specific details on setting up a project and config.json files. If you need more information on a specific function or class, call help() with an argument of the function or class that you would like more information on.
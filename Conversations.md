Conversations probably are the most important part to know about and use properly in this framework.
This article focuses on explaining its functionality and how it's supposed to be used.

## What is a Conversation?
The `Conversation` class is a fundamental component of the project that manages conversations between a client and a server using Java. It represents a conversation with a request and a response between two partners. This class is designed to handle various aspects of communication, error handling, and response processing.

## Purpose

The primary purpose of the `Conversation` class is to facilitate communication between a client and a server by managing the following aspects:

- **Request and Response Handling**: It manages the exchange of request and response messages between the client and the server.

- **Error Handling**: The class handles errors that may occur during communication, including exceptions and error responses from the server.

- **Timeout Management**: It allows specifying a timeout for responses, ensuring that responses are received within a specified time frame.

- **Concurrent Response Processing**: The class supports concurrent response processing, enabling multiple responses to be handled simultaneously.

## Key Features

Here are some key features and components of the `Conversation` class:

- **Thread-Safe**: The class is designed to be thread-safe, allowing multiple threads to interact with it concurrently.

- **Response Handlers**: It provides the flexibility to define custom response handlers to process incoming responses.

- **Error Handling**: The class includes error handling mechanisms to manage exceptions and error responses.

- **Timeout Management**: You can set a timeout for responses, and the class will handle timeouts gracefully.

- **Concurrent Response Processing**: It supports concurrent processing of responses, which is useful when dealing with multiple clients.

## Usage

To use the `Conversation` class effectively, consider the following steps:

1. **Obtaining an instance**: An instance will be returned by every write operation to the client

2. **Response Handling**: Define how you want to handle responses using the `onResponse` method. You can customize the response handling logic according to your application's requirements.

3. **Error Handling**: Use the `onExcept` method to specify how errors should be handled when they occur.

4. **Timeout Configuration**: Set the response timeout using the `waitFor` method to ensure that responses are received within a specific time frame.

5. **Concurrent Processing**: If needed, enable concurrent response processing using the `enableConcurrentResponseProcessing` method.

## Examples

Here's an example of how to create and use a `Conversation` object:

```java
// Create a Conversation object
Conversation<MyRequest, MyResponse> conversation = new Conversation<>(client, request, conversationUID, MyResponse.class);

// Define a custom response handler
conversation.onResponse((req, response) -> {
    // Handle the response
    // ...
});

// Set a timeout for responses
conversation.waitFor(5000, TimeUnit.MILLISECONDS);
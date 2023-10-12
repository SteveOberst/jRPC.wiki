Thank you for considering contributing to our project! We welcome contributions from the community to make this project better. Please take a moment to review this document to understand how you can contribute.

## Table of Contents

- [How to Contribute](#how-to-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Code Contribution](#code-contribution)
- [Development Setup](#development-setup)
- [Code Style](#code-style)
- [License](#license)

## How to Contribute

### Reporting Bugs

If you encounter a bug in the project, please follow these steps to report it:

1. Ensure the bug is not already reported by searching the [issue tracker](https://github.com/SteveOberst/jRPC/issues).
2. If no similar issue exists, [open a new issue](https://github.com/SteveOberst/jRPC/issues/new) and provide as much detail as possible, including:
   - A clear and descriptive title.
   - A step-by-step description of how to reproduce the issue.
   - Information about your environment (e.g., operating system, browser, version of the project).
   - Any relevant error messages or logs.

### Suggesting Enhancements

If you have ideas for enhancements or new features, we'd love to hear them! To suggest an enhancement:

1. Check if there's an existing enhancement request in the [issue tracker](https://github.com/SteveOberst/jRPC/issues).
2. If there isn't, [create a new issue](https://github.com/SteveOberst/jRPC/issues/new) with a clear and descriptive title.
3. Describe the enhancement or feature you're proposing and why it would be valuable.

### Code Contribution

We welcome code contributions! To contribute code to the project, follow these steps:

1. Fork the repository to your GitHub account.
2. Clone your forked repository to your local machine.
3. Create a new branch for your changes: `git checkout -b feature/your-feature-name`.
4. Make your changes, following the [code style guidelines](#code-style).
5. Test your changes thoroughly.
6. Commit your changes with clear and concise commit messages.
7. Push your branch to your GitHub repository: `git push origin feature/your-feature-name`.
8. Create a pull request from your branch to the main project repository.

Our team will review your pull request and provide feedback. Once your contribution is accepted, it will be merged into the project.

## Development Setup

To contribute to this project, you'll need to set up a development environment that meets the following requirements:

- **Java Version**: Java 17 is required for this project. Ensure you have Java 17 installed on your development machine.

### Building the Project

Before you start contributing, follow these steps to build the project and set up your development environment:

1. **Clone the Repository**: Fork and clone the project repository to your local machine using `git clone`.

2. **Build the Root Project**: Run the following command in the root project directory to build all subprojects:

```bash
./gradlew shadowJar
```

This command will compile the code, run tests, and create any necessary artifacts.

### Building Subprojects
If you're working on a specific subproject within this repository, we recommend using the shadowJar task provided by Gradle to build the project. This task packages the project and its dependencies into a single JAR file, which can be useful for distribution and deployment.

To build a specific subproject using the shadowJar task, navigate to the subproject directory and run:

```bash
./gradlew shadowJar
```
This command will generate the JAR file in the build/libs/ directory of the subproject.

By following these development setup instructions, you'll be ready to contribute to the project. Feel free to reach out to the community or maintainers if you encounter any issues during setup or have questions about the development process.

## Code Style

In this project, we mostly adhere to the standard Oracle coding conventions for Java. These conventions are widely accepted in the Java community and help maintain code consistency and readability. Here are some key aspects of the Oracle coding conventions:

### Naming Conventions

- **Classes and Interfaces**: Class and interface names should start with an uppercase letter and use camel case (e.g., `MyClass`, `MyInterface`).

- **Methods and Variables**: Method and variable names should start with a lowercase letter and use camel case (e.g., `myMethod`, `myVariable`).

- **Constants**: Constant names should be in uppercase with underscores separating words (e.g., `MAX_VALUE`, `PI`).

- **Interfaces and Abstract classes**: Interfaces and abstract classes should not be prefixed with I, A, Abstract or anything alike.

### Indentation and Spacing

- Use a four-space indentation for code blocks.

- Avoid using tabs; use spaces for indentation.

- Maintain a consistent spacing style around operators (e.g., `+`, `-`, `=`, etc.) for improved readability.

- For methods that require generic parameters that are not defined on class-level but on method-level, there should be a new-line after the generic type parameter.

- For very long functions that take a lot of parameters, every parameter should be on their own line append a newline after the opening bracket.

```java
public class JRPCClient /*...*/ {
    @NonBlocking
    public <TRequest extends Packet, TResponse extends Packet>
    Conversation<TRequest, TResponse> publish(final @NonNull TRequest packet,
                                              final @NonNull MessageTarget target,
                                              final @Nullable Class<TResponse> expectedResponse,
                                              final @Nullable ConversationUID conversationUID) {

        return handler.write(packet, target, expectedResponse, conversationUID);
    }
}
```

### Braces

- Opening braces (`{`) should be on the same line as the control statement (e.g., `if`, `for`, `while`).

- Closing braces (`}`) should be on their own line.

```java
if (condition) {
    // Code here
} else {
    // Code here
}
```
### Everything's final
We follow a principle in which every local and class variable should be decalered __final__ unless there is a reason for it not to be. This has multiple effects such as:
- clearly communicates your intent
- allows the compiler and virtual machine to perform minor optimizations
- clearly flags items which are simpler in behaviour - final says, "If you are looking for complexity, you won't find it here."

### Comments
Use meaningful comments to explain complex algorithms, important decisions, or non-trivial code sections.

Avoid excessive comments that merely repeat what the code does.

Javadoc comments should be used for documenting classes, methods, and interfaces.

### Imports
Organize imports and remove any unused ones.
Other Considerations
Follow the Single Responsibility Principle (SRP) and maintain concise and focused methods and classes.

Aim for self-explanatory code by using meaningful variable and method names.

By following these Oracle conventions, we ensure that our codebase remains consistent and approachable for all contributors. When making contributions, please keep these conventions in mind to maintain code quality and readability.

## License

By contributing to this project, you agree that your contributions will be licensed under the project's [LICENSE](https://github.com/SteveOberst/jRPC/blob/master/LICENSE.md). Make sure to read and understand the license before contributing.

Thank you for contributing to jRPC! Your contributions are greatly appreciated.
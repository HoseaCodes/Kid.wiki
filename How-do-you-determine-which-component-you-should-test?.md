Determining which React components to unit test involves considering several factors to ensure effective testing coverage:

1. **Complexity**: Focus on testing components that contain logic or behavior that significantly impacts the application's functionality. Components handling state management, data fetching, or user interactions typically benefit from unit tests.

2. **Reusability**: Prioritize testing components that are reused across multiple parts of your application. This ensures that bugs or changes in these components don't propagate throughout the app.

3. **Criticality**: Test components critical to core features or business logic of the application. For example, components handling authentication, data manipulation, or critical UI elements should be thoroughly tested.

4. **Dependencies**: Test components that interact with external dependencies, such as APIs (including Firebase services), state management libraries (like Redux or React Context), or other third-party libraries.

5. **Edge Cases**: Identify components where edge cases and error conditions are likely to occur. Testing these scenarios helps ensure robustness and reliability.

6. **UI Complexity**: Consider testing complex UI components with intricate rendering logic or conditional rendering based on props or state changes.

7. **New or Changed Code**: Test components that have been recently developed or modified. This ensures that changes do not introduce unintended side effects or regressions.

### Practical Steps to Determine:

- **Code Review**: During code reviews, assess whether a component's logic warrants testing based on the above criteria.

- **Functional Requirements**: Refer to functional requirements and user stories to identify components critical to meeting these requirements.

- **Prioritization**: Prioritize testing of components that have a higher likelihood of impacting the application's functionality, performance, or user experience.

By following these guidelines, you can effectively prioritize and determine which React components to unit test, ensuring comprehensive testing coverage while optimizing testing efforts.
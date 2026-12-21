# React Interview Questions and Answers – With Solutions

**Level:** Fresher and Junior React Developer  
**Coverage:** React fundamentals, features, JSX, components, props, Virtual DOM, SPA, routing, and one-way data flow  
**Version context:** React 18/19 concepts and React Router v6

---

## 1. React – Introduction and Features

### Q1. What is React?
**Answer:** React is an open-source JavaScript library for building user interfaces. It helps developers create interactive applications using reusable components.

### Q2. Why is React called a JavaScript library and not a framework?
**Answer:** React primarily focuses on the UI layer. Developers can choose additional libraries for routing, state management, and HTTP communication. A framework generally provides a more complete application structure and a wider set of built-in conventions.

Examples:
- React Router – routing
- Redux – state management
- Axios – HTTP communication

### Q3. What are the main features of React?
**Answer:**
1. Component-based architecture
2. JSX
3. Declarative UI
4. One-way data flow
5. Reusable components
6. Hooks
7. Efficient UI updates through reconciliation
8. Support for server rendering through React-based frameworks

### Q4. What are the advantages of React?
**Answer:**
- Components can be reused.
- UI code can be organized into smaller units.
- React updates the DOM based on changes to the UI.
- It has a large ecosystem and community.
- It can be integrated into existing applications.
- React concepts are also used in React Native for mobile development.

### Q5. What are the limitations of React?
**Answer:**
- React focuses mainly on the UI, so additional libraries may be needed.
- JSX may be unfamiliar to beginners.
- Developers need a good understanding of JavaScript.
- Client-rendered applications may need additional work for SEO and initial loading.
- The ecosystem changes over time, so developers need to keep learning.

### Q6. What is the difference between React and Angular?

| React | Angular |
|---|---|
| JavaScript UI library | Full frontend framework |
| Developed by Meta and the React community | Developed by Google and the Angular community |
| Commonly uses JSX | Uses HTML templates |
| Supports JavaScript and TypeScript | Uses TypeScript |
| Flexible choice of supporting libraries | Provides an integrated framework with routing, forms, dependency injection, etc. |
| Commonly uses external routing libraries | Provides Angular Router |

### Q7. What is the difference between React and JavaScript?
**Answer:** JavaScript is a programming language. React is a JavaScript library used to build user interfaces. JavaScript provides the language features; React provides tools and abstractions for describing and updating UI.

### Q8. Why is React popular for frontend development?
**Answer:** React is popular because it supports reusable components, declarative UI development, a large ecosystem, flexible integration, and efficient UI updates. It is also widely adopted in industry.

---

## 2. JSX – JavaScript XML

### Q9. What is JSX in React?
**Answer:** JSX stands for JavaScript XML. It is a JavaScript syntax extension that lets developers write HTML-like markup inside JavaScript.

```jsx
function Welcome() {
    return <h1>Welcome to React!</h1>;
}
```

### Q10. Why do we use JSX in React?
**Answer:** JSX makes UI code easier to read because markup and related JavaScript can be written together.

Without JSX:

```javascript
const element = React.createElement(
    'h1',
    null,
    'Welcome to React!'
);
```

With JSX:

```jsx
const element = <h1>Welcome to React!</h1>;
```

### Q11. Is JSX mandatory in React?
**Answer:** No. JSX is optional. React elements can also be created with JavaScript APIs such as `createElement`. JSX is widely used because it makes UI code more readable and maintainable.

### Q12. How does JSX get converted into JavaScript?
**Answer:** A build tool or compiler transforms JSX into JavaScript calls. For example, JSX can be transformed using the modern JSX runtime or into `React.createElement` calls, depending on the build configuration.

```jsx
const element = <h1>Hello</h1>;
```

Conceptually, this describes an element with the `h1` type and the text `Hello`.

### Q13. Can we write JavaScript expressions inside JSX?
**Answer:** Yes. Put JavaScript expressions inside curly braces.

```jsx
function App() {
    const username = "Ashu";

    return (
        <div>
            <h1>Welcome {username}</h1>
            <h2>Sum: {10 + 20}</h2>
        </div>
    );
}
```

### Q14. What is the purpose of curly braces `{}` in JSX?
**Answer:** Curly braces create a JavaScript expression position inside JSX. They can be used for variables, calculations, function calls, and conditional expressions.

```jsx
const name = "Ashu";
return <h1>Hello {name}</h1>;
```

### Q15. What are the rules for writing JSX?
**Answer:**
1. Return one root element or a Fragment from a component.
2. Close all JSX tags.
3. Use `className` for CSS classes.
4. Use camelCase for React event props, such as `onClick`.
5. Use curly braces to embed JavaScript expressions.
6. Use expressions rather than statements such as `if` directly inside JSX markup.

### Q16. What is the difference between JSX and HTML?

| JSX | HTML |
|---|---|
| JavaScript syntax extension | Markup language |
| Commonly used in React components | Used to structure web pages |
| Uses `className` | Uses `class` |
| Uses `htmlFor` for a label's associated control | Uses `for` |
| Embeds JavaScript expressions with `{}` | JavaScript is not embedded in HTML markup in the same way |
| JSX is transformed before the browser executes it | Browsers parse HTML directly |

### Q17. Why do we use `className` instead of `class` in JSX?
**Answer:** React uses the DOM property name `className` to set an element's CSS class. This distinguishes it from the JavaScript keyword `class`.

```jsx
<h1 className="heading">Welcome</h1>
```

### Q18. Why should JSX return a single parent element?
**Answer:** A component's return value must describe one root React element. Multiple sibling elements can be wrapped in a parent element or Fragment.

Incorrect:

```jsx
return (
    <h1>Hello</h1>
    <p>Welcome</p>
);
```

Correct:

```jsx
return (
    <div>
        <h1>Hello</h1>
        <p>Welcome</p>
    </div>
);
```

### Q19. What are React Fragments?
**Answer:** Fragments group multiple elements without adding an extra DOM node.

```jsx
function App() {
    return (
        <>
            <h1>Hello</h1>
            <p>Welcome to React</p>
        </>
    );
}
```

---

## 3. Components – Functional Components

### Q20. What is a component in React?
**Answer:** A component is a reusable, independent piece of UI. Examples include a header, footer, login form, product card, or navigation bar.

### Q21. What are the different types of components in React?
**Answer:** React components are commonly written as:
1. Function components
2. Class components

Modern React development generally uses function components with Hooks. Class components remain supported.

### Q22. What is a functional component?
**Answer:** A function component is a JavaScript function that returns React elements describing the UI.

```jsx
function Welcome() {
    return <h1>Welcome to React!</h1>;
}

export default Welcome;
```

### Q23. What is the difference between functional and class components?

| Function component | Class component |
|---|---|
| Defined as a JavaScript function | Defined as a JavaScript class extending `React.Component` |
| Uses Hooks for state and other React features | Uses `this.state`, `this.setState`, and lifecycle methods |
| Does not use `this` to access component state | Uses `this` to access instance properties |
| Usually less boilerplate | Usually more boilerplate |
| Preferred for modern React development | Still supported, often found in older codebases |

### Q24. How do you create a functional component?
**Answer:** Define a JavaScript function whose name starts with a capital letter and return JSX.

```jsx
function Login() {
    return (
        <div>
            <h2>Login Page</h2>
        </div>
    );
}

export default Login;
```

### Q25. Can a functional component return multiple elements?
**Answer:** Yes. Wrap the elements in a parent element or a Fragment.

```jsx
function App() {
    return (
        <>
            <h1>React</h1>
            <p>JavaScript library</p>
        </>
    );
}
```

### Q26. What is component reusability?
**Answer:** Component reusability means creating a component once and using it in multiple places, often with different props.

```jsx
function Student(props) {
    return <h2>{props.name}</h2>;
}

function App() {
    return (
        <>
            <Student name="John" />
            <Student name="David" />
            <Student name="Smith" />
        </>
    );
}
```

### Q27. What is the difference between a component and an element?
**Answer:** A component is a function or class that describes part of the UI. An element is a React description of what should appear in the UI.

```jsx
function Welcome() {
    return <h1>Hello</h1>;
}

const element = <Welcome />;
```

Here, `Welcome` is the component and `<Welcome />` creates a React element that refers to it.

### Q28. How do you export and import components in React?
**Answer:** There are two common approaches.

**Named export:**

```jsx
export function Welcome() {
    return <h1>Welcome</h1>;
}
```

Import:

```jsx
import { Welcome } from './Welcome';
```

**Default export:**

```jsx
function Welcome() {
    return <h1>Welcome</h1>;
}

export default Welcome;
```

Import:

```jsx
import Welcome from './Welcome';
```

---

## 4. Props – Properties

### Q29. What are props in React?
**Answer:** Props (short for properties) are inputs passed from a parent component to a child component. They allow components to receive data and functions.

```jsx
function Welcome(props) {
    return <h1>Welcome {props.username}</h1>;
}

function App() {
    return <Welcome username="Ashu" />;
}
```

### Q30. Why do we use props in React?
**Answer:** Props make components reusable and allow parent components to configure what child components display or do.

For example, one `Student` component can display different student names using different props.

### Q31. Are props mutable or immutable?
**Answer:** Props are read-only from the receiving component's perspective. A child component should not modify its props. If data needs to change, the component that owns the data should update its state and pass the new value down.

### Q32. Can we modify props inside a child component?
**Answer:** No. A child should not directly modify props. It can request a change by calling a callback function supplied by the parent.

### Q33. How do you pass data from a parent component to a child component?
**Answer:** Pass values as attributes on the child component. The child receives them through its `props` parameter.

```jsx
function Child(props) {
    return <h2>{props.message}</h2>;
}

function Parent() {
    return <Child message="Hello from Parent" />;
}
```

### Q34. Can we pass functions as props?
**Answer:** Yes. Functions can be passed as props so a child can notify the parent about an event.

```jsx
function Child(props) {
    return (
        <button onClick={props.handleClick}>
            Notify Parent
        </button>
    );
}

function Parent() {
    function showMessage() {
        alert("Button clicked in Child");
    }

    return <Child handleClick={showMessage} />;
}
```

### Q35. What is the difference between props and state?

| Props | State |
|---|---|
| Passed into a component | Managed by a component |
| Read-only to the receiving component | Updated using React state setters |
| Used to configure child components | Used for data that changes over time |
| Parent commonly supplies props | Component that owns state controls its updates |

### Q36. What are default props?
**Answer:** A default value is used when a prop is not provided. Function components commonly use JavaScript default parameters.

```jsx
function Welcome({ name = "Guest" }) {
    return <h1>Welcome {name}</h1>;
}
```

If `name` is not passed, the component displays `Guest`.

### Q37. What is prop destructuring?
**Answer:** Destructuring extracts prop values into local variables, making component code shorter.

Without destructuring:

```jsx
function Welcome(props) {
    return <h1>Hello {props.name}</h1>;
}
```

With destructuring:

```jsx
function Welcome({ name }) {
    return <h1>Hello {name}</h1>;
}
```

### Q38. Can we pass objects and arrays as props?
**Answer:** Yes. Props can contain strings, numbers, booleans, arrays, objects, functions, and React elements.

```jsx
function Student(props) {
    return (
        <div>
            <h2>{props.student.name}</h2>
            <p>Course: {props.student.course}</p>
        </div>
    );
}

function App() {
    const student = {
        name: "John",
        course: "React"
    };

    return <Student student={student} />;
}
```

---

## 5. Virtual DOM and Real DOM

### Q39. What is DOM?
**Answer:** DOM stands for Document Object Model. It is the browser's object-based representation of an HTML document. JavaScript can use DOM APIs to read and modify the page.

### Q40. What is Virtual DOM in React?
**Answer:** Virtual DOM is a common term for React's in-memory representation of UI elements. React uses its element descriptions and reconciliation process to determine what changes need to be committed to the browser DOM.

### Q41. What is the difference between Real DOM and Virtual DOM?

| Browser DOM | React's in-memory UI representation |
|---|---|
| Represents the actual document in the browser | Describes the UI React intends to render |
| Can be manipulated using browser DOM APIs | Updated through React rendering and reconciliation |
| Changes can cause browser style, layout, and paint work | Helps React calculate necessary DOM changes |
| Is the page structure the user interacts with | Is not itself the visible browser document |

### Q42. How does Virtual DOM improve React performance?
**Answer:** React compares the new UI description with the previous one during reconciliation and commits the required changes to the browser DOM. This can avoid unnecessary DOM operations. Performance also depends on component design, rendering work, and browser work.

### Q43. What is reconciliation in React?
**Answer:** Reconciliation is the process React uses to compare the previous rendered element tree with the next one and determine what updates are needed.

### Q44. What is the role of the Diffing Algorithm in React?
**Answer:** React uses reconciliation heuristics to compare element trees efficiently. For example, elements of different types generally produce different subtrees, while keys help React match items in lists across renders.

### Q45. Does React update the entire DOM whenever state changes?
**Answer:** No. A state update can cause React components to render again. React then reconciles the result and commits the necessary changes to the browser DOM. A component render does not mean the entire browser DOM is replaced.

---

## 6. Single Page Application (SPA)

### Q46. What is a Single Page Application (SPA)?
**Answer:** A Single Page Application is a web application that loads an initial HTML document and then updates the displayed content as users navigate or interact, commonly without requesting a completely new HTML page for every navigation.

Examples include many dashboard, mail, and social applications.

### Q47. What is the difference between SPA and MPA?

| SPA | MPA |
|---|---|
| Usually uses one main HTML document | Uses multiple page documents |
| Navigation commonly updates content on the client | Navigation commonly requests another page from the server |
| Can provide smooth transitions after initial load | Each page navigation may involve a full document load |
| Often uses client-side routing | Often uses server-side routing |

### Q48. How does a Single Page Application work?
**Answer:**
1. The browser requests the application.
2. The server returns the initial HTML and required assets.
3. JavaScript loads and starts the application.
4. User interactions update application state.
5. React renders the relevant UI changes.
6. A client-side router can change the URL and display another view without requesting a new HTML document.

The application may still make API requests to the server for data.

### Q49. What are the advantages and disadvantages of SPA?
**Advantages:**
- Smooth navigation after the initial load.
- UI can update without a full-page reload.
- Frontend and backend APIs can be developed separately.
- Shared application state can be maintained across views.

**Disadvantages:**
- Initial JavaScript loading can be larger.
- SEO and initial rendering may need additional configuration.
- Client-side routing needs to be configured correctly.
- Browser history and fallback routing need to be handled.

### Q50. Why is React commonly used to develop SPAs?
**Answer:** React supports reusable components, state-driven rendering, and declarative UI updates. Libraries such as React Router provide client-side routing, making React suitable for SPA development.

---

## 7. React Routing

### Q51. What is routing in React?
**Answer:** Routing determines which component or view should be displayed based on the current URL. In a React SPA, routing is commonly handled on the client side.

### Q52. Why do we need React Router?
**Answer:** React Router helps build navigation between views without reloading the entire HTML document. It supports routes, links, nested routes, URL parameters, and programmatic navigation.

Install:

```bash
npm install react-router-dom
```

### Q53. What is the difference between BrowserRouter and HashRouter?

| BrowserRouter | HashRouter |
|---|---|
| Uses the browser History API | Uses the URL hash (`#`) |
| Example: `/about` | Example: `/#/about` |
| Requires server fallback configuration for direct route requests | Hash portion is not sent to the server |
| Produces cleaner URLs | URLs contain a hash |

### Q54. What is the purpose of Routes and Route?
**Answer:**
- `Routes` groups route definitions and renders the best matching route.
- `Route` maps a URL path to the element to render.

```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function Home() {
    return <h2>Home Page</h2>;
}

function About() {
    return <h2>About Page</h2>;
}

function App() {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
            </Routes>
        </BrowserRouter>
    );
}

export default App;
```

### Q55. What is the difference between Link and NavLink?

| Link | NavLink |
|---|---|
| Used for navigation | Used for navigation |
| Does not automatically expose active-route state | Provides an `isActive` state |
| Suitable for ordinary navigation links | Useful for navigation menus that highlight the current route |

Example:

```jsx
import { Link, NavLink } from 'react-router-dom';

function Navbar() {
    return (
        <nav>
            <Link to="/">Home</Link>

            <NavLink
                to="/about"
                className={({ isActive }) =>
                    isActive ? "active" : ""
                }
            >
                About
            </NavLink>
        </nav>
    );
}
```

### Q56. What is the purpose of useNavigate()?
**Answer:** `useNavigate()` is a React Router Hook used to navigate programmatically.

```jsx
import { useNavigate } from 'react-router-dom';

function Login() {
    const navigate = useNavigate();

    function handleLogin() {
        // Perform login validation here
        navigate('/home');
    }

    return (
        <button onClick={handleLogin}>
            Login
        </button>
    );
}
```

### Q57. What is the purpose of useParams()?
**Answer:** `useParams()` reads dynamic parameters from the current URL.

```jsx
import { useParams } from 'react-router-dom';

function ProductDetails() {
    const { id } = useParams();

    return <h2>Product ID: {id}</h2>;
}
```

Route:

```jsx
<Route path="/products/:id" element={<ProductDetails />} />
```

For `/products/101`, the `id` value is `101`.

### Q58. What is dynamic routing?
**Answer:** Dynamic routing uses URL parameters to display content based on values in the URL.

Example:

```jsx
<Route path="/student/:id" element={<StudentDetails />} />
```

URLs such as `/student/101` and `/student/102` can display different student records using the same component.

### Q59. What is nested routing?
**Answer:** Nested routing allows routes to be defined inside other routes. It is useful when multiple pages share a common layout.

```jsx
import { Outlet } from 'react-router-dom';

function Dashboard() {
    return (
        <div>
            <h1>Dashboard</h1>
            <Outlet />
        </div>
    );
}
```

Route configuration:

```jsx
<Routes>
    <Route path="/dashboard" element={<Dashboard />}>
        <Route path="profile" element={<h2>Profile</h2>} />
        <Route path="settings" element={<h2>Settings</h2>} />
    </Route>
</Routes>
```

The child route appears where the parent renders `<Outlet />`.

### Q60. What is the difference between client-side routing and server-side routing?

| Client-side routing | Server-side routing |
|---|---|
| Routing is handled in the browser | Server determines the response for a URL |
| Common in SPAs | Common in traditional multi-page applications |
| Can change views without a full document reload | Navigation commonly requests a new document |
| Often uses React Router in React applications | Often uses backend routes and templates |

---

## 8. One-Way Data Flow

### Q61. What is one-way data flow in React?
**Answer:** One-way data flow means data is passed from parent components to child components through props. A child does not directly change the parent's state. It can call a callback provided by the parent to request a change.

### Q62. In which direction does data flow in React?
**Answer:** Data flows from parent to child through props. When a child needs a parent-owned value changed, it can call a function passed through props. The parent then updates its state.

### Q63. Can a child component directly modify the parent's state?
**Answer:** No. A child should not directly modify the parent's state. The parent can pass a callback function to the child, and the child can call that function to request an update.

### Q64. How can a child component communicate with its parent?
**Answer:** The parent passes a callback function as a prop. The child calls that function when an event occurs.

```jsx
function Child({ onMessage }) {
    return (
        <button onClick={() => onMessage("Hello Parent")}>
            Send Message
        </button>
    );
}

function Parent() {
    function receiveMessage(message) {
        alert(message);
    }

    return <Child onMessage={receiveMessage} />;
}
```

### Q65. What is lifting state up in React?
**Answer:** Lifting state up means moving shared state to the closest common parent of the components that need it. The parent passes the state and update functions to its children through props.

Example:

```jsx
import React, { useState } from 'react';

function Child({ username, setUsername }) {
    return (
        <input
            value={username}
            onChange={(e) => setUsername(e.target.value)}
        />
    );
}

function Parent() {
    const [username, setUsername] = useState("");

    return (
        <div>
            <h2>Username: {username}</h2>
            <Child
                username={username}
                setUsername={setUsername}
            />
        </div>
    );
}

export default Parent;
```

### Q66. What are the advantages of one-way data flow?
**Answer:**
- Makes data movement easier to understand.
- Helps identify which component owns the state.
- Makes components easier to test and maintain.
- Reduces unexpected changes to shared data.
- Supports predictable UI updates.

### Q67. How do props support one-way data flow?
**Answer:** Props provide the mechanism for passing data from a parent to a child. The child receives the values as read-only inputs. If the child needs a change, it can call a callback supplied by the parent.

### One-way data flow – Diagram

```text
       Parent Component
            |
            | Props (data)
            v
       Child Component
            |
            | Callback function
            v
       Parent Component
            |
            | Updates its state
            v
       React renders updated UI
```

---

## 9. Most Important Questions for Practical Interviews

| Priority | Interview question |
|---|---|
| High | Explain the difference between Props and State. |
| High | Explain Virtual DOM and how React updates the UI. |
| High | Explain JSX and JSX vs HTML. |
| High | Explain one-way data flow. |
| High | How do you create and reuse components? |
| High | How do you pass data between components? |
| High | What is React Router and why is it used? |
| High | What is SPA? |
| Medium | What is reconciliation? |
| Medium | What is lifting state up? |
| Medium | What are React Fragments? |
| Medium | What is the difference between Link and NavLink? |

---

## 10. Suggested Preparation Order

1. React Introduction and Features
2. SPA – Single Page Application
3. Components and Functional Components
4. JSX and JSX vs HTML
5. Props and Props Passing
6. One-Way Data Flow
7. Virtual DOM and Reconciliation
8. React Router
9. Practical React Application

## Interview Preparation Tips

- Explain each concept in your own words.
- Write a small code example for every important concept.
- Understand the difference between related concepts.
- Practice scenario-based questions.
- Build a small React application to demonstrate your knowledge.

---

**End of React Interview Questions and Answers**

---
type: NoteCard
createdAt: null
viewedAt: 2025-09-28T16:04:19.707Z
---

# Web Dependency Injection
Dependency injection (DI) is a system that enables objects to get dependencies (other objects) from external sources instead of objects creating these dependencies, thus decoupling objects from their dependencies.

In modern web frameworks dependency injection can be achieved using different ways, such as:

*   Props: Passing objects and services to components
*   Global state: A state that is accessible across an app (e.g., React context API)
*   Provider: A way to make data available to multiple components

We will cover ways of DI in some of our labs and projects.

Below is an example that illustrate DI using an `authService`:

```auto
// Dependency (service)
const AuthService = {
  login: () => console.log("Logged in"),
  logout: () => console.log("Logged out")
};

// Component using dependency injection
function App({ authService }) {
  return (
    <div>
      <button onClick={authService.login}>Login</button>
      <button onClick={authService.logout}>Logout</button>
    </div>
  );
}

// Usage
function AppWrapper() {
  const authService = { login: () => console.log("Logged in"), logout: () => console.log("Logged out") };
  return <App authService={authService} />;
}
```


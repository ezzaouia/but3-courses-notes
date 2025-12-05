---
type: NoteCard
createdAt: null
viewedAt: 2025-10-02T07:50:35.024Z
---

# Understanding React Props
Props are read-only data passed down from a parent component to a child component. They are used to customize the behavior and appearance of a component. Props can be data attributes (values) or functions.

```js
import React from 'react';

function Greeting(props) {
// same as function Greeting({ name }) { and then using name
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  // name prop is passed to Greeting component
  return <Greeting name="Sarah" />;
}
```


**Problem**: Multiples of Components, Multiples of services, Thusands of state updates every day. Question will be arise who changed the cart?, when was it changed?, why was it changed?, can we undo it?, can we replay all chages?

Shared Service + Signal does not provide answer to these questions.

**Solution: NgRx**

- NgRx is not about storing the state, Signal already do that.
- NgRx is **about controlling how state changes**.

## NgRx Architecture

```text
    Component
        |
Dispatch Action
        |
        ↓
    Reducer
        |
    Update State
        |
        ↓
    Store
        |
    Selector
        |
        ↓
    Component
(UI Automatically Updates)
```

**Why so many steps?**

- Because every state changes is Predictable, Traceable, Debuggable, Reproducible

## Store

- Holds shared **application's state**.
- Every component reads this store.

**Note :** In Shared service, any component can update the value of the state, but In NgRx a component can not update the value state directly, it only can request to change, but it can read it.

## Action

- An Action is a plain object that describes an event in the application. It **requests a state change** but does not change the Store itself.
- Nothing will be changed until an Action is dispatched.
- Action describe an event.

**Example:**

**cart.actions.ts**

```ts
import { createAction } from '@ngrx/store';

export const addToCart = createAction(
    '[Cart] Add Item',
    props<{ productId: number }>()
);
```

**Dispatching Action from Component**

```ts
this.store.dispatch(
    addToCart({productId: 101});
)
```

```ts
// NgRx conceptually creates
{
    type: '[Cart] Add Item',
    productId: 101
}
```

## Reducers

- Actually **updates the state**.
- It is a function that receives the current state, receives an Action and returns a new state, they never modify the existing state.

Flow

```text
┌──────────────────────┐
│    Current State     │
│          +           │
│        Action        │
└──────────────────────┘
           ↓
        Reducer
           ↓
       New State
           ↓
   UI Automatically Updates
```

**Reducer code**

```ts
export const cartReducer = createReducer(
    initialState,

    on(addToCart, (state, { productId }) => ({
        ...state,
        count: state.count + 1
    }))
);
```

## Selector

- **Reading Data from the Store.**
- A Selector is a function that extracts a specific piece of data from the Store.
- Selector encapsulates the Store structure. Instead os `store.count`, use `selectCart` directly.

```ts
export const selectCart = createSelector(
    selectCartState,
    state => state.count
)
```

```ts
// Read data through Component using State
cartCount$ = this.store.select(selectCart);
```

`cartCount$` automatically emits the new value.

## Effects

- An Effect listen for an Action, performs a **side effect** (like an External Operations/API call), and then dispatches another action.
- Asynchronous call.

Complete Flow:

```text
    Component
        |
    Dispatch Action
        |
        ↓
┌─────────────────┐
│     Effect      │
│  (API Request)  │
└─────────────────┘
        |
    Success / Failure
        |
        ↓
    New Action
        |
        ↓
┌─────────────────┐
│     Reducer     │
│ (Updates State) │
└─────────────────┘
        |
        ↓
    New State
        |
        ↓
    UI Automatically
        Updates
```

**Why Dispatch another Action ? :** Because only Reducer can update the store. Effect does not update the store, and Reducer can only interact through an Action, so need to Dispatch an another action.

```ts
loadEmployee$ = createEffect(() => 
    this.action$.pipe(
        ofType(loadEmployees),

        switchMap(() => 
            this.employeeService.getEmployees()
        )
    )
);
```

| Class         | Responsibility                                |
| ------------- | --------------------------------------------- |
| **Component** | Dispatch Action and display data              |
| **Action**    | Describe what happened                        |
| **Effect**    | Call Spring Boot and dispatch Success/Failure |
| **Reducer**   | Create the new state                          |
| **Store**     | Hold application state                        |
| **Selector**  | Read specific data from the Store             |
| **Service**   | Perform HTTP calls                            |
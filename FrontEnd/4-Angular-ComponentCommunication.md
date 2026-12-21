# Parent-Child Communication

2 components have parent-child relationship when one component is used inside another component's HTML template.

```ts
// Child Component's component.ts
@Component({
    selector: 'app-child',
    template: `<h2>Child Component</h2>`
})
export class ChildComponent { }

// Parent Component's component.html
<h1>Parent Component</h1>
<app-child></app-child>
```

## Parent Component ➜ Child Component

- Data contains at the **parent component.ts** file is passed to the component.html using **property binding**.
- Then child component's **component.ts** file receives it using the `@Input()` decorator.

- Example:

```ts
// Parent Component
parentName = "Vrajesh";

// Parent Template
// Left: Child's @Input
// Right : Parent's variable
<app-employee-details
    [childName] = "parentName">
</app-employee-details>
```

```ts
// Child Component
exmport class EmployeeDetailsComponent {
    @Input()
    childName!: string;
}

// Child Template
<h2> {{ childName }} </h2>
```

## Child Component → Parent Component

- The function in the child component's component.ts file emits an event using the `@Output()` decorator and `EventEmitter`.
- The parent component's component.html file listen to the event using **event binding**.
- The parent component's component.html file calls the function defined in the parent component's component.ts file.

- Example:

```ts
// Child Component
@Component({
    selector: 'app-employee-list',
    templateUrl: './employee-list.component.html'
})
export class EmployeeListComponent {
    @Output()
    name = new EventEmitter<string>();

    selectEmployee() {
        this.name.emit("Vrajesh");
    }
}

// Child Template
<button (click) = "selectEmployee()"></button>
```

```ts
// Parent Template
<app-employee-list
    (name) = "showEmployee($event)">
</app-employee-list>

// Parent Component
showEmployee(empName: string){
    console.log(empName);
}
```

Conceptually, Angular's `EventEmitter` use the `Subject` to send events to its subscribers.

Child:

```ts
class EventEmitter<T>  extends Subject<T> {

    emit(value: T) {
        super.next(value);
    }
}
```

Parent:

```ts
const eventEmitter = employeeListComponent.name;

eventEmitter.subscribe(value => {
    console.log(value);
});
```
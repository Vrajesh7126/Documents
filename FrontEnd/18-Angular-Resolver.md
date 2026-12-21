**Resolver :**
- Generally what happens that the component has been created and then we fetches the required data.
- But what if data fetching takes time or data is not exist yet? then it doesn't make sense to create the component.
- For this solution, we've used Resolver which fetches the data and then component gets created.

## Without Resolver

```
URL /employees/101
       ↓
Angular creates EmployeeComponent  ← Component is ACTIVE
       ↓
Component calls API
       ↓
Data arriving (can take time)
       ↓
UI displays employee
```

## With Resolver

```
URL /employees/101
       ↓
Angular asks Resolver:
"Give me employee 101"
       ↓
Resolver calls API
       ↓
WAIT ⏳
       ↓
Employee data received
       ↓
NOW Angular creates/activates EmployeeComponent
       ↓
Component already has employee data
```

## Example:

Configure the Route

```js
{
  path: 'employees/:id',
  component: EmployeeComponent,
  resolve: {
    employee: EmployeeResolver
  }
}
```

**Resolver**

```ts
export const EmployeeResolver: ResolveFn<Employee> = (route) => {

    const service = inject(EmployeeService);

    // Before opening EmployeeComponent, get the employee
    const id = Number(route.paramMap.get('id'));

    return service.getEmployee(id);
};
```

**Service**

```ts
@Injectable({ providedIn: 'root' })
export class EmployeeService {

    constructor(private http: HttpClient) {}

    // The service calls the API
    getEmployee(id: number) {
       return this.http.get<Employee>(`/api/employees/${id}`);
    }
}
```

**Component**

```ts
constructor(private route: ActivatedRoute) {}

ngOnInit() {
       const employee = this.route.snapshot.data['employee'];

       console.log(employee);
}
```

- `ActivatedRoute` gives the information about current URL.
- It provides:
       - **Route param**.
       - **Query param**.
       - **Data passed by a Resolver**.
- `EmployeeResolver` fetches the employee data from the `EmployeeService` and stores it into the `employee`.
- At `Component`, that data is available through `ActivatedRoute`'s `employee` property.

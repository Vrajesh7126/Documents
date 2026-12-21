# Lazy Loading
- Instead of loading all the component initially, **load when needed** and visited by the user.
- Once it loaded lazily then it stores into the browser caches and keeps the loaded code, and If user request after it then it is loaded from this cache, instead of doing the network call again.

- instead of :
```ts
{
    path: 'employees',
    component: EmployeeComponent
}
```

## Module based (Old Approach)

- In Angular, a Module is a container that groups related components, directives, pipes and services together.

Example:

- Suppose you have an Employee feature containing:
    - EmployeeComponent
    - EmployeeListComponent
    - EmployeeDetailsComponent

**employee.module.ts**

```ts
@NgModule({
    declarations: [
        EmployeeComponent,
        EmployeeListComponent,
        EmployeeDetailsComponent
    ],
    imports: [
        CommonModule
    ]
})
export class EmployeeModule {}
```

```ts
{
    path: 'employees',
    loadChildren: () => 
        import('./employee/employee.module')    // indicates employee.module.ts file
            .then(m => m.EmployeeModule)
}
```

- When someone visits `/employees`, Angular loads `EmployeeModule` lazily.
- `import()` dynamically loads the TypeScript file when needed.

## Component based (New Approach) (Angular 15 & above)

- Modern Angular prefer standalone components.

```ts
{
    path: 'employees',
    loadComponent: () =>
        import('./employee/employee.component')
            .then(m => m.EmployeeComponent)
}
```

- **loadComponent** : Means don't load it now, load when user navigates to `/employees`.

# Lazy Loading of Child Routes using Standalone Components

- Instead of keeping all routes in app.routes.ts, we can organize them into separate feature-based routing files (e.g., `employee.routes.ts` and `product.routes.ts`).
- `app.routes.ts` acts as the main routing file and connects these feature routes.
- Used for **better code organization and maintainability**.

**Project Structure**

```
app/
 ├── app.routes.ts
 ├── employee/
 │    └── employee.routes.ts
 └── product/
      └── product.routes.ts
```

**Main routing (app.routes.ts)**

```ts
export const routes: Routes = [
    {
        path: 'employees',
        loadChildren: () => 
            import('./employee/employee.routes')
                .then(m => m.employeeRoutes)
    },
    {
        path: 'products',
        loadChildren: () =>
            import('./product/product.routes')
                .then(m => m.productRoutes)
    }
];
```

-Here `loadChildren` in standalone mode loads a child route configuration.

**Employee routing (employee.routes.ts)**

```ts
export const employeeRoutes: Routes = [
    {
        path: '',
        loadComponent: () =>
            import('./employee-list.component')
                .then(m => m.EmployeeListComponent)
    },
    {
        path: 'add',
        loadComponent: () =>
            import('./employee-add.component')
                .then(m => m.EmployeeAddComponent)
    }
];
```

**Product routing (product.routes.ts)**

```ts
export const productRoutes: Routes = [
    {
        path: '',
        loadComponent: () =>
            import('./product-list.component')
                .then(m => m.ProductListComponent)
    },
    {
        path: 'add',
        loadComponent: () =>
            import('./product-add.component')
                .then(m => m.ProductAddComponent)
    }
];
```

How URL will work:

| URL              | Routing file       | Component loaded      |
| ---------------- | ------------------ | --------------------- |
| `/employees`     | employee.routes.ts | EmployeeListComponent |
| `/employees/add` | employee.routes.ts | EmployeeAddComponent  |
| `/products`      | product.routes.ts  | ProductListComponent  |
| `/products/add`  | product.routes.ts  | ProductAddComponent   |
- [Form](#form)
    - [Template Driven Form](#template-driven-form)
    - [Form Validation](#form-validation)
        - [Accessing validation state](#accessing-validation-state)
    - [Reactive Forms](#reactive-forms)
    - [Custom Validators](#custom-validators)

# Form

- A Form is used to collect user input, validate it and submit data.

## Template Driven Form
- Form logic is handled in the **HTML** template.
- Can take an input from the HTML form using `ngModel` (2 way binding). 
- For simple forms.

```ts
import { FormModule } from '@angular/forms';    // FormModule requires for the ngModel

export class employeeComponent {
    employeeName = "";

    save(){
        console.log(this.employeeName);
    }
}
```

```html
<input
    type = "text"
    [(ngModel)] = "employeeName"  <!-- Component variable that stores the value -->
    name = "employeeName" <!-- Identification inside the form control -->
>

<button (click) = "save()">
```

- User types "Vrajesh", employeeName variable updated to "Vrajesh", and vice-versa (because of 2-way binding)

## Form Validation

### Built in validation

- Use validator within the HTML component.

| Validator   | Purpose                         |
| ----------- | ------------------------------- |
| `required`  | Field cannot be empty           |
| `minlength` | Minimum number of characters    |
| `maxlength` | Maximum number of characters    |
| `pattern`   | Must match a regular expression |
| `email`     | Must be a valid email           |

```html
<input
    type = "text"
    name = "employeeName"
    [(ngModel)] = "employeeName"
    required        <!-- This field is required -->
    minLength = 3   <!-- Validation of min length of 3 -->
>
```

### Accessing validation state

```html
<input
    name = "employeeName"
    [(ngModel)] = "employeeName"
    required
    #name = "ngModel"   <!-- Angular creates a object called name -->
>

<!-- Showing an error message using name object -->
<div *ngIf = "name.invalid && name.touched">
    Name is required
</div>

<!-- Disable submit button if form is invalid -->
<button [disabled] = "employeeForm.invalid">
    Save
</button>
```

- Angular automatically keeps the track of every form control by creating an angular object.

| Property         | Meaning                         |
| ---------------- | ------------------------------- |
| `name.valid`     | Field is valid                  |
| `name.invalid`   | Field is invalid                |
| `name.touched`   | User clicked and left the field |
| `name.untouched` | User hasn't interacted yet      |
| `name.dirty`     | Value has changed               |
| `name.pristine`  | Value hasn't changed            |

- Initially Input is empty
    - valid = false
    - invalid = true
    - touched = false
    - untouched = true
    - dirty = false
    - pristine = true

- User clicks input and leaves empty
    - valid = false
    - invalid = true
    - touched = true
    - untouched = false
    - dirty  = false
    - pristine = true

- User enters "Vrajesh"
    - valid = true
    - invalid = false
    - touched = true
    - untouched = false
    - dirty = true
    - pristine = false

- Why touched & untouched? : If user opens the page and user hasn't even looked at the form yet.

```html
<!-- Without touched, user will be display an error -->
<div *ngIf = "name.invalid">
    Name is required
</div>
```

```html
<!-- With touched -->
<div *ngIf = "name.touched && name.invalid">
    Name is required
</div>
```

## Reactive Forms
- Form logic is handled in the **TypeScript** component.
- Uses **FormControl**, **FormGroup** and **FormBuilder**.

### FormControl
- Represent a **single input field**.

```ts
username = new FormControl('');
password = new FormControl('');
```

```ts
// Get their values
console.log(this.username.value);
console.log(this.password.value);
```

**Usage in HTML**

```html
<input [formControl]="username">
<input [formControl]="password">
```

### FormGroup
- Combines **multiples `FormControl`**.

```ts
loginForm = new FormGroup({
    username: new FormControl(''),
    password: new FormControl('')
});
```

```ts
// Get form values
console.log(this.loginForm.value);

// Output
{
    username: 'Vrajesh',
    password: 'password123'
}
```

**Usage in HTML**

```html
<form [formGroup]="loginForm">  <!-- Connects the HTML form to the FormGroup -->
    <!-- Each input is bound to its respective FormControl -->
    <input formControlName="username">
    <input formControlName="password">
</form>
```

### FormBuilder
- Simplifies the creation of **FormGroup** and **FormControl**.
- **Use case :** When creating forms with multiple controls, especially **complex or dynamic forms to reduce boilerplate code**.

```ts
constructor(private fb: FormBuilder) {}

loginForm = this.fb.group({
    username: [''],
    password: ['']
});
```

**Usage in HTML**

```html
<form [formGroup]="loginForm">
    <input formControlName="username">
    <input formControlName="password">
</form>
```

**Things we can achieve using Reactive Forms but not in Template-driven Forms**
- Control over form is easy.
- Add/Remove controls at runtime.
- Easier to implements the nested forms.
- Easier for cross field validation.
- `FormControl` provides `valueChanges` Observable to perform an operation when value changes. (In Template-driven Forms, we need to access form control through `NgModel` and need to subscribe the changes.)

## Custom Validator
- Allows you to define your own validation logic.

```ts
import { AbstractControl, ValidationErrors } from '@angular/forms';

function usernameValidator(control: AbstractControl): ValidationErrors | null {
    if (control.value?.includes('admin')) {
        return { 'usernameInvalid': true };
    }
    return null;
}
```

- Returns an error object if validation fails.
- Returns `null` if validation succeeds.

**Apply it to FormControl**

```ts
username = new FormControl('', [
    usernameValidator
]);
```

**Display Validation Error**

```html
<input [formControl]="username">

<div *ngIf="username.hasError('usernameInvalid')">
    <p>Username cannot contain 'admin'</p>
</div>
```

Use cases Example:
- Username must not contain restricted words.
- Password must contain at least one special character.
- Password and confirm password must match.
- Email must be in a valid format.
- Age must be above 18.
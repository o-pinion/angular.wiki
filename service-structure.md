## Where to import which service

### Global
Contains the code that is imported only once and used across the entire application  
- Should be imported only once, usually into the `app.module.ts` 
- Services are `{provideIn: 'root'}` And therefore singletons

**Example:** AppThemeService, SessionService, DarkModeService, ...

```typescript
@Injectable({
  providedIn: 'root',
})
export class sessionService {/** ... **/}
```

### Folder structure
```typescript
src
└── app
    └── core
        └── services
            ├── [name].service.ts
            ├── session.service.ts // example
            └── dal.service.ts // example
```

### Shared
Meant to be **imported multiple time** across the project  
**Example:** `userService`, `labelService`, `...`

```typescript
@Injectable()
export class loaderService {/** ... **/}
```

### Folder structure
```typescript
src
└── app
    └── shared
        └── services
            └── loader.service.ts  // <-- Here
```

### Local
This service will be **injected into the component directly**  
```typescript
@Injectable()
export class pageService {/** ... **/}
```

### Folder structure
```typescript
src
└── app
    └── pages
        └── [page]
            ├── [page].component.html
            ├── [page].component.ts
            ├── [page].module.ts
            └── [page].service.ts 
```

### Import
```typescript
// [page].module.ts
@NgModule({
  declarations: [],
  imports: [],
  providers: [pageService], // <-- Here
})
```
or
```typescript
// [page].component.ts
@Component({
  standalone: true,
  declarations: [],
  imports: [],
  providers: [pageService], // <-- Here
})
```

## Naming conventions
As service communicate with the API, and this later follow a [structured logic](https://github.com/o-pinion/api/wiki), name should try to stay standardized to let us reuse the logic without adding any changes.

### Methods
```typescript
@Injectable()
export class myService {
  $items = signal<any[]>([])
  $item = signal<any>()

  getItem() {}
  getItems() {}

  addItem() {}
  addItems() {}

  putItem() {}

  deleteItem() {}
  deleteItems() {}
}
```
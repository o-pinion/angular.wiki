## my.module.ts
Example on how the module.ts should be structured.  

```typescript

export function myFactory(_myService: MyService) {
  return async () => await _myService.init()
}

@NgModule({
  imports: [
    CommonModule, // <-- CommunModule, NgIf, NgFor, ... does not need any comments

    // Forms
    FormsModule,
    ReactiveFormsModule,
    MatFormFieldModule,

   // Shared
   SharedModule, // <-- Barrel import
  
   // Components
   StandaloneComponent, // <-- Standalone component first
   ComponentModule,

   // Fragments
 
   // Layouts

   // Modals

   // Pipes
   
   // Services

   // Vendors
  ],
  exports: [
  ],
  providers: [
    { provide: VARIABLE, useValue: `Johndo` },
    {
      provide: APP_INITIALIZER,
      useFactory: myFactory,
      deps: [MyService],
      multi: true,
    },
    AnyService,
    {
      provide: BaseService,
      useExisting: AnyService,
    },
  ],
})
```
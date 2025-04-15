## Shared
### Fragments
Basic, atomic components that do **not** use any other components
- **Examples**: `Button`, `chip`, `label`, ...
- **Naming convention**: 
   - File: `button.fragment.ts`
   - Class: `ButtonFragment`

![100a535ed3d5b81c51f4b34c53fb0ccb5c76312fe4bd98413c377a4c1cd2b01d-102925](https://github.com/rbalet/angular-opinionated/assets/44493964/374b3250-3420-410d-826c-23730e87ca5e)

### Components
A complex structure of elements
- **Examples**: `Sidebar`, `Card`, `Table`, ...
- **Naming convention**: 
   - File: `sidebar.component.ts`
   - Class: `SidebarComponent`

![Component example](https://github.com/rbalet/angular-opinionated/assets/44493964/e4982da5-3400-4f14-8620-a6967409fab5)

### Pages
Route destinations, typically mapped to URLs
- **Examples**: `Home`, `Login`, `Blogs`, ...
- **Naming convention**: 
   - File: `home.page.ts`
   - Class: `HomePage`

### Layouts
Define the structure and positioning of UI areas
- **Examples**: Main website layout _(Sidenav, main content & footer)_, Auth layout _(logo & Centered container)_ , Article (Header, Content), ...
- **Naming convention**: 
  - File: `main.layout.ts`
  - Class: `MainLayout`

|Name|Example lg|Example sm|
|---|---|---|
|Main Layout|![c7fa6857a85da04e5d7f76a820a255c6ee15704e1a99c56a29ae34a9e328b4c1-102927](https://github.com/rbalet/angular-opinionated/assets/44493964/cc5b10d1-c2be-4a21-a3c2-d24ef0972523)|![4d8f4a2e55fbf8487a873f4ddea0de19862064b15cbcbc92596a946f37f0c848-102929](https://github.com/rbalet/angular-opinionated/assets/44493964/e892371b-878e-4def-92ff-61d9e1024c1a)|
|Page Layout|![2768547a32937d69fb5f61bfdf516e2c020a61d54c30c5aeb5c9a0563164582f-102928](https://github.com/rbalet/angular-opinionated/assets/44493964/c75d766b-bf39-4907-b4fe-756ce5d34b51)|![c7f3db750c96b81b497d8410e381cb57506f38f0b91be03a29f8105210cc8bee-102930](https://github.com/rbalet/angular-opinionated/assets/44493964/02acd4e3-c508-463f-9d70-9ff13eb7dbe9)|



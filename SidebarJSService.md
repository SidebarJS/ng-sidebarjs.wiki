# Methods
<details>
  <summary>init(options: SidebarConfig): SidebarJS</summary>
  <p>Create a SidebarJS instance and return it</p>
</details>
<details>
  <summary>open(sidebarName?: string): void</summary>
  <p>Open sidebar with the same name, if name is undefined the service will open the default sidebar</p>
</details>
<details>
  <summary>close(sidebarName?: string): void</summary>
  <p>Close sidebar with the same name, if name is undefined the service will close the default sidebar</p>
</details>
<details>
  <summary>toggle(sidebarName?: string): void</summary>
  <p>Toggle sidebar with the same name, if name is undefined the service will toggle the default sidebar</p>
</details>
<details>
  <summary>isVisible(sidebarName?: string): boolean</summary>
  <p>Return true|false if the sidebar with the same name is visible, if name is undefined the service will check the default sidebar.</p>
</details>
<details>
  <summary>setPosition(position: 'left' | 'right', sidebarName?: string): void</summary>
  <p>Change the sidebar position, if name is undefined the service will change position of default sidebar</p>
</details>
<details>
  <summary>elemHasListener(elem: HTMLSidebarElement, value?: boolean): boolean</summary>
  <p>Return true|false if element has listenerFlag. Value argument will set explicitly the listenerFlag</p>
</details>
<details>
  <summary>destroy(sidebarName?: string): void</summary>
  <p>Destroy the sidebar instance, if name is undefined the service will destroy the default sidebar</p>
</details>
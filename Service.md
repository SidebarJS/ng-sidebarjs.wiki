# SidebarJSService
<details>
  <summary>init(options: SidebarConfig): SidebarJS</summary>
  <p>Create a SidebarJS instance and return it. You should never call it.</p>
</details>
<details>
  <summary>open(sidebarName?: string): void</summary>
  <p>Open sidebar with the same name, if name is undefined the service will open the default sidebar</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public openSidebar(sidebarName?: string): void {
    this.sidebarjsService.open(sidebarName);
  }
}
```
</details>
<details>
  <summary>close(sidebarName?: string): void</summary>
  <p>Close sidebar with the same name, if name is undefined the service will close the default sidebar</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public closeSidebar(sidebarName?: string): void {
    this.sidebarjsService.close(sidebarName);
  }
}
```
</details>
<details>
  <summary>toggle(sidebarName?: string): void</summary>
  <p>Toggle sidebar with the same name, if name is undefined the service will toggle the default sidebar</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public toggleSidebar(sidebarName?: string): void {
    this.sidebarjsService.toggle(sidebarName);
  }
}
```
</details>
<details>
  <summary>isVisible(sidebarName?: string): boolean</summary>
  <p>Return true|false if the sidebar with the same name is visible, if name is undefined the service will check the default sidebar.</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public isVisibleSidebar(sidebarName?: string): boolean {
    return this.sidebarjsService.isVisible(sidebarName);
  }
}
```
</details>
<details>
  <summary>setPosition(position: 'left' | 'right', sidebarName?: string): void</summary>
  <p>Change the sidebar position, if name is undefined the service will change position of default sidebar</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public setSidebarPosition(position: 'left'|'right', sidebarName?: string): void {
    this.sidebarjsService.setPosition(position, sidebarName);
  }
}
```
</details>
<details>
  <summary>elemHasListener(elem: HTMLSidebarElement, value?: boolean): boolean</summary>
  <p>Return true|false if element has listenerFlag. Value argument will set explicitly the listenerFlag</p>

```javascript
import { Component } from '@angular/core';
import { SidebarJSService, HTMLSidebarElement } from 'ng-sidebarjs';

@Component({
  selector: 'my-app',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  constructor(
    private sidebarjsService: SidebarJSService
  ) {}

  public hasSidebarListener(elem: HTMLSidebarElement, value?: boolean): boolean {
    return this.sidebarjsService.elemHasListener(elem)
  }
}
```
</details>
<details>
  <summary>destroy(sidebarName?: string): void</summary>
  <p>Destroy the sidebar instance, if name is undefined the service will destroy the default sidebar. You should never call it.</p>
</details>
<details>
  <summary>SidebarConfig</summary>

```javascript
interface SidebarConfig {
  component?: HTMLElement;
  container?: HTMLElement;
  background?: HTMLElement;
  documentMinSwipeX?: number;
  documentSwipeRange?: number;
  nativeSwipe?: boolean;
  nativeSwipeOpen?: boolean;
  position?: string;
  backdropOpacity?: number;
}
```
</details>

<details>
  <summary>SidebarBase</summary>

```javascript
interface SidebarBase {
  open(): void;
  close(): void;
  toggle(): void;
  isVisible(): boolean;
  setPosition(position: string): void;
}
```
</details>

<details>
  <summary>HTMLSidebarElement</summary>

```javascript
interface HTMLSidebarElement extends HTMLElement {
  sidebarjsListener?: boolean;
}
```
</details>
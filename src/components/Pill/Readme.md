```js
import Button from '../Button';
<div>
  <Pill theme="secondary">
    PILLLLLLL
  </Pill>
  <Pill theme="primary">
    Pill ONE
  </Pill>
  <Pill theme="success">
    Pill Two
  </Pill>
  <Pill theme="danger">
    <span>Pill Three</span><Button noStyle={true} iconOnly={true} iconType="xmark" size="fit" type="button" />
  </Pill>
  <Pill theme="warning">
    Pill Four
  </Pill>
  <Pill theme="info">
    Pill Five
  </Pill>
</div>
```
```js
import Button from '../Button';
<div>
  <Pill theme="secondary-outline">
    PILLLLLLL
  </Pill>
  <Pill theme="primary-outline">
    Pill ONE
  </Pill>
  <Pill theme="success-outline">
    Pill Two
  </Pill>
  <Pill theme="danger-outline">
    <span>Pill Three</span><Button noStyle={true} iconOnly={true} iconType="xmark" size="fit" type="button" />
  </Pill>
  <Pill theme="warning-outline">
    Pill Four
  </Pill>
  <Pill theme="info-outline">
    Pill Five
  </Pill>
</div>
```
```js
import Button from '../Button';
<>
  <div>
    <Pill theme="secondary square">
      PILLLLLLL
    </Pill>
    <Pill theme="primary square">
      Pill ONE
    </Pill>
    <Pill theme="success square">
      Pill Two
    </Pill>
    <Pill theme="danger square">
      <span>Pill Three</span><Button noStyle={true} iconOnly={true} iconType="xmark" size="fit" type="button" />
    </Pill>
    <Pill theme="warning square">
      Pill Four
    </Pill>
    <Pill theme="info square">
      Pill Five
    </Pill>
  </div>
  <div>
    <Pill theme="secondary-outline square">
      PILLLLLLL
    </Pill>
    <Pill theme="primary-outline square">
      Pill ONE
    </Pill>
    <Pill theme="success-outline square">
      Pill Two
    </Pill>
    <Pill theme="danger-outline square">
      <span>Pill Three</span><Button noStyle={true} iconOnly={true} iconType="xmark" size="fit" type="button" />
    </Pill>
    <Pill theme="warning-outline square">
      Pill Four
    </Pill>
    <Pill theme="info-outline square">
      Pill Five
    </Pill>
  </div>
</>
```

Add `sm` to the theme for a smaller pill. It works with every colour, outline and `square`.

```js
import Button from '../Button';
<>
  <div>
    <Pill theme="secondary sm">
      Default
    </Pill>
    <Pill theme="primary sm">
      Managed by SSO
    </Pill>
    <Pill theme="success sm">
      Active
    </Pill>
    <Pill theme="danger sm">
      <span>Removed</span><Button noStyle={true} iconOnly={true} iconType="xmark" size="fit" type="button" />
    </Pill>
    <Pill theme="warning sm">
      Legacy
    </Pill>
    <Pill theme="info sm">
      This workspace
    </Pill>
  </div>
  <div>
    <Pill theme="secondary-outline sm">
      Default
    </Pill>
    <Pill theme="primary-outline sm">
      Managed by SSO
    </Pill>
    <Pill theme="success-outline sm square">
      Active
    </Pill>
    <Pill theme="danger-outline sm square">
      Removed
    </Pill>
  </div>
</>
```

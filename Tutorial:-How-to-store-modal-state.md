In this article, I will describe two different ways to handle modal dialogs with cerebral. Modals can be difficult to handle since they often need to be managed globally, i.e. outside the flow of normal page components, so that they can be rendered using different styles or stacked in case of nested dialogs. 

The most common pattern that I have encountered that fulfills these requirements is generally through the use of a service.

> Note: this tutorial will be using mithril for its views along with msx (equivalent to jsx for React) for describing component templates. The concepts can be applied to any other view system

# Method 1: a dialog service

```javascript
// modal.js

// This stack will take care of all open modals
const stack = [];

class Modal {
   constructor (body, props = {}) {
      this.body = body;
      this.attributes = props;

      // A reference to the modal itself needs to passed
      // down to the child component so it can dismiss/close
      // the modal
      this.attributes.modal = this;
   }

   open () {
      // Add a the modal to the stack for rendering
      stack.push(this);

      // This promise will be resolved when the
      // modal.close() is called and rejected when
      // modal is otherwise dismissed (ex: when escape key
      // is pressed, backdrop is clicked, modal.dismiss() 
      // is called)
      this.deferred = Promise.defer();
   }

   close ( value ) {
      stack.pop(this);
      this.deferred.resolve( value );
   }

   dismiss ( reason ) {
      stack.pop(this);
      this.deferred.reject( reason );
   }

}

m.mount(document.querySelector('.Modal-container'), {
   view: () => stack.map((modal) => (
      <div className='Modal--backdrop' 
         onclick={() => modal.dismiss('backdrop clicked')} >
         <div className='Modal--content'>
            {/* Render the modal content here */}
            {m.component(modal.body, modal.attributes)}
         </div>            
      </div>
   ))
});

module.exports = Modal;
```

To open a dialog, it will need to be triggered from some location in your application,
for instance:

```javascript
// userComponent.js
const modal = require('./modal.js');
const UserProfile = require('./userProfileComponent.js');

const User = {
   controller () {
      this.user = fetchUser();

      this.openProfile = () => {
         new modal(UserProfile, { user: this.user })
            .open()
            .then(
               function modalClosed () {},
               function modalDismissed () {}
            );
      };
   },

   view: (ctrl) => (
      <div className='User-avatar' onclick={ctrl.openProfile}>
         <img src={ctrl.user.imgUrl}>
      </div>
   ) 
};

module.exports = User;
```

The User component described above imports the modal service, in the `openProfile` function, creates a new modal. The modal service needs to be provided the component that will be rendered inside the modal, in this case `UserProfile`, as well as any props that need to be supplied for that component, in this case `{ user }`. The modal service will then add itself to the supplied props so that the rendered component can trigger close/dismiss as necessary.

Here is a sample of the UserProfile component:

```javascript
// userProfileComponent.js

const UserProfile = {
   controller (props = {}) {
      this.name = m.prop(props.user.name || '');
      this.bio = m.prop(props.user.bio || '');

      this.save = function () {
         // save user profile details...
         
         if (props.modal) props.modal.close();
      }

      this.exit = function () {
         if (props.modal) props.modal.dismiss();
      }
   },

   view: (ctrl) => (
      <div className='UserProfile'>
         <button className='float-right' onclick={ctrl.exit}>
            Close profile
         </button>

         <label>Name</label>
         <input value={ctrl.user.name()}
            oninput={m.withAttr('value', ctrl.user.name)} />

         <label>Bio</label>
         <textarea oninput={m.withAttr('value', ctrl.user.bio)}>
            {ctrl.user.bio()}
         </textarea>

         <button type='submit' onclick={ctrl.save}>
            Save changes
         </button>
      </div>
   )
};

module.exports = UserProfile;
```

# Problems with above approach

For the most part the above approach is fairly sane. The concerns of each component are reasonably separated. Except for some minor implementation details being left out for the sake of clarity, the above code will work just fine. However, it can be made better with some small changes but, first let's discuss the problems.

1. The `User` component tells the modal service when to open the modal and the `UserProfile` component uses the modal instance provided to it, to close and dismiss the modal. This form of code is called **imperative**, meaning the components are triggering the required behaviour in each other, so to some degree the components have to be aware of each other and know each other's api. For example, the statement `if (props.modal) props.modal.close();` in `UserProfile` depends on the modal instance being provided.

2. The state of whether a modal is open or closed needs to be store and manipulated from multiple places. The modal service needs to maintain it in the stack, `User` components holds onto it with a promise and `UserProfile` checks for it in the `if (props.modal)` statements

3. `User` component cannot directly render `UserProfile`; it needs to provide the unrendered component to the modal service so that the modal instance can be added to the props. This adds some complexity to the each component. This is a little easier with React's higher order components, however, in that case, the complexity is still there but is handled by React.

# Method 2: Modal as a component

```javascript
// modal-component.js

// Stack is now an ES6 set as it makes adding and
// removing easier. An array can still be used but
// modal component will have to ensure it is unique
const stack = new Set();

const Modal = {
   config (ctrl) {
      // Addition and removal from modal stack
      // now occurs based on component lifecycle
      return function (el, isInitialized, ctx) {
         // New modal element created, so add it 
         // to the stack
         if (!isInitialized) {
            stack.add(ctrl);
         }

         // Modal element removed so remove it from
         // the stack
         ctx.onunload = () => {
            stack.delete(ctrl);
            ctrl.dismiss();
         }
      };
   },
   controller (props) {
      this.dismiss = props.onDismiss || _.noop;
   },
   view (ctrl, props, children) {
      // Modal body can now be anything; we simply
      // update the reference on each render
      ctrl.body = children;
   }
};

m.mount(document.querySelector('.Modal-container'), {
   view: () => stack.map((modal) => (
      <div className='Modal--backdrop' onclick={() => stack.delete(modal)} >
         <div config={Modal.config(modal)} className='Modal--content'>
            {/* No props passed here; simple wrap and render the body */}
            {modal.body}
         </div>   
      </div>
   ))
});

module.exports = Modal;
```
As you can see the modal stack now respects the modal content's lifecycle and there are fewer hooks needed for components. Instead of a dismiss method, the modal component not receives `onDismiss` callback which propagates events upwards to the consumer component.  

```javascript
// userComponent.js
const Modal = require('./modal.js');
const UserProfile = require('./userProfileComponent.js');

const User = {
   controller () {
      this.user = fetchUser();
      this.isProfileOpen = false;
      this.toggleModal = () => {
         this.isProfileOpen = !this.isProfileOpen;
      };
   },

   view: (ctrl) => (
      <div className='User-avatar' onclick={ctrl.toggleModal}>
         <img src={ctrl.user.imgUrl}>
      </div>
      {!ctrl.isProfileOpen ? '' : (
         <Modal onDismiss={ctrl.toggleModal}>
            <UserProfile user={ctrl.user} onClose={ctrl.toggleModal} />
         </Modal>
      )}
   ) 
};

module.exports = User;
```
The `User` service now just maintains a state flag `isProfileOpen` which it toggles as necessary. When the flag is true, it renders the modal component and its content.

```javascript

// userProfileComponent.js

const UserProfile = {
   controller (props = {}) {
      this.name = m.prop(props.user.name || '');
      this.bio = m.prop(props.user.bio || '');

      this.save = function () {
         // save user profile details...
         
         this.exit();
      }

      this.exit = props.onClose || _.noop;
   },

   view: (ctrl) => (
      <div className='UserProfile'>
         <button className='float-right' onclick={ctrl.exit}>
            Close profile
         </button>

         <label>Name</label>
         <input value={ctrl.user.name()}
            oninput={m.withAttr('value', ctrl.user.name)} />

         <label>Bio</label>
         <textarea oninput={m.withAttr('value', ctrl.user.bio)}>
            {ctrl.user.bio()}
         </textarea>

         <button type='submit' onclick={ctrl.save}>
            Save changes
         </button>
      </div>
   )
};

module.exports = UserProfile;
```
Similar to the modal component, the `UserProfile` component no longer calls methods on a modal instance. It simple receives an event callback in props which it uses to propagate the close modal or save modal clicks upwards.

# Benefits of the component approach

1. As mentioned above, the `Modal` component no longer needs to be called, meaning there are no `modal.open()`, `modal.close()` calls any more to trigger modal behavior. Modal opens automatically when rendered and the `onDismiss` callback is triggered when it is closed. In the first case, the methods triggered some behaviour and now the behaviour is automatic based on some state and some events are triggered when behaviour occurs. This is the difference between imperative and declarative code and we have made our code more declarative and state driven.

2. Additionally, the state of the modal is now contained in a single flag (in this case `isProfileOpen`), which is stored in a single place (the `User` component) which is also where the `Modal` component and contents are declared making it very easy to understand the structure and behaviour of the application.

3. Modal contents are easier to declare as there is no need to provide modal close/dismiss hooks to the `UserProfile` component. That component no longer needs to be aware of whether it is in a modal or not, and is more flexible as a result. It only needs to manage its own state.

# Storing modal state with cerebral

Storing modal state in cerebral (or flux, etc.) using Method 1 is very difficult due to the need to maintain multiple types of state (stack, promise, props) but much easier with Method 2 (single true/false flag). Here is how:

First, let's setup the cerebral controller with some initial state
```javascript
// controller.js

const Model = require(/* use any cerebral store */);
const Controller = require('cerebral');

const initialState = {
  user: {
    isProfileOpen: false,
    profile: {
      name: '',
      bio: ''
    }
  },
  route: {
    url: '',
    title: ''
  }
};

module.exports = Controller(Model(initialState));
```

Let's define a cerebral actions and signals to toggle the modal

```javascript
cerebral.signal('showUserProfile', function showUserProfile (__, state) {
   state.set(['user', 'isProfileOpen'], true);
});

cerebral.signal('hideUserProfile', function hideUserProfile (__, state) {
   state.set(['user', 'isProfileOpen'], false);
});
```
Now in our user component

```javascript
// userComponent.js
const Modal = require('./modal.js');
const UserProfile = require('./userProfileComponent.js');

const cerebral = require('./controller.js');

const User = {
   controller () {
      this.user = fetchUser();
      this.isProfileOpen = function () {
         return cerebral.get(['user', 'isProfileOpen']);
      };
      // Call cerebral signals to show and hide profile
      this.showProfile = cerebral.signal.showUserProfile;
      this.hideProfile = cerebral.signal.hideUserProfile;
   },

   view: (ctrl) => (
      <div className='User-avatar' onclick={ctrl.showProfile}>
         <img src={ctrl.user.imgUrl}>
      </div>
      {!ctrl.isProfileOpen() ? '' : (
         <Modal onDismiss={ctrl.hideProfile}>
            <UserProfile user={ctrl.user} onClose={ctrl.hideProfile} />
         </Modal>
      )}
   ) 
};

module.exports = User;
```
And that should be all the changes necessary to integrate cerebral for state storage.  As you can see these changes were minimal since with Method 2 all of our state was already centralized in the User component.

These changes would need to be extensive under Method 1 and I failed a few times before getting guidance from @christianalfoni on how to do it more declaratively.

Hope this tutorial was helpful for you.
This is a living document!

## General

### JavaScript, ES6 and TypeScript
 - ES6 standard library
   - Use polyfills, most of the time to placate IE11
     - [promises](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise)
       - Use [es6-promise](https://github.com/stefanpenner/es6-promise)
     - [fetch](https://developer.mozilla.org/en/docs/Web/API/Fetch_API)
       - Use [isomorphic-fetch](https://github.com/matthew-andrews/isomorphic-fetch)
     - Apply polyfills once per suite/application, at the highest point in your dependency chain 
     
 
 - Never `export default`
 - Favour `const` over `let`, never use `var`
 
 - Code style
   ```typescript
   import * as _ from "lodash";
   import * as React from "react";


   export class MyReactComponent extends React.Component<Props, State> {

       public render() {
           
           protected myCheckboxElement: HTMLInputElement;
    
           const classes = [
               "first-class",
               "second-class",
           ];
    
           return <div className={classes.join(" ")}>
           
               <h2>This is a Heading!</h2>
               
               <input
                   name="my_checkbox"
                   value="When an element has lots of attributes, chop them down."
                   onChange={(e) => this.uiEventHappened(e.target.value)}
                   ref={(element) => this.myCheckboxElement = element}
                   type="checkbox"
                   checked={true}
               </input>
                   
               <p>
                   I've had better results always splitting paragraphs into multiple lines. Don't be afraid of whitespace.
                   
                   <span>Helps keep things like this clean.</span>
                   
                   { this.renderMessage() }
               </p>
           </div>
       }
       
       protected renderMessage() {
       
           if(this.props.showBooleanMessage) {
               
               return "Don't overdo boolean checks, readability is impacted by how quickly you can rationalize them.";
           }
           else if(!_.isEmpty(this.props.showMessage)) {
           
               return "If your check needs more, rely on lodash to help keep with that rule by using truthy/falsy rollup logic.";
           }
           
           // It's okay to let a method like this fall through and return nothing if it serves you.
       }

       // All event handling blocks should be async.
       protected async uiEventHappened(identifier: string) {

            // Thunktors should return promises!
            await this.props.conductBusinessAction(identifier);
       }
   }
   ```

### React

- If you need a reference to a DOM element in your component, use the newer `private` property and `ref={(element) => this.element = element}` syntax

### React & Redux

 - Don't pass redux data around in events that are happening react-side. Allow anything interested in an event to obtain the data from redux
 - Be mindful of the fact that react components have internal state and redux maintains state for the application on a whole - the two are not the same and shouldn't be conflated
 - Avoid using state at all costs. Allow the redux cycle to handle reflecting changes to user input
 - Components should never reference the state model
  - Instead, they should use one or more interfaces representing the various keys they need
 - Components should only take copies of values they need
 - Components should never trigger server hits, instead they should accept an `on*: Promise<any>` prop which allows the containing interfaces to orchestrate when saves happen
 - All Components should have a model defining the subset of data they are interested in from the store. This model is different to `Props`, however `Props` *can* extend it!

### Redux & Stores

 - You never change the store directly. The store is updated by returning a new copy of data in a reducer.
 - Toplevel items of every store should be `data` and `configuration`
  - `configuration` is immutable and will always come from the server, it should never be written to by the client or sent back to the server
 - Reducers belong to stores and are typically model-specific
 - Redux action types must be universally unique (But human readable!) names.
 
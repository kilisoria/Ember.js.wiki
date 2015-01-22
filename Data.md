![](http://emberjs.com/images/about/ember-productivity-sm.png)

**Ember.js**

### Main Concepts

* SPA Framework to create web applications.
* Use the MVC Pattern.
* Follow Conventions.
* URL/ URI Semantic.

###Keys
* Handlebars templates.
* Router.
* Components/ Helpers.
* Models.
* Route.
* Controller.

http://emberjs.com/guides Where you coud find the details for each key/ topic.

###Quick Notes

[Notes](https://github.com/kilisoria/Ember.js/wiki/Data/Notes)

**OBJECT** 
* Classes & Instances
   * Simple way to create one =>  `Ember.Object.create({});`
* Computed Properties
   * ` fullName: function() {
       return this.get('firstName') + ' ' + this.get('lastName');
       }.property('firstName', 'lastName')`
   * Build a new property by synthesizing other properties.
* Observers
   * Are synchronous `Ember.run.once(this, 'processFullName');`
   * Should contain behavior that reacts to changes in another property.
* Binding <br/>
   * one-way/ two-way 
   * Ensure objects in two different layers are always in sync.
 
**APPLICATION**
* Main <br/>
  * The first step to creating an Ember.js application: ` window.App = Ember.Application.create();`

**TEMPLATES**
* Template
  * Important key ` {{outlet}}` 
* Handlebars
  * Templating library `<script type="text/x-handlebars">`
  * `data-template-name` (Reusable control o portion of code) `<script type="text/x-handlebars" data-template-name="say-hello">`
  * Each template has an associated controller: this is where the template finds the properties that it displays.
* Conditionals
  * `{{#if}}  {{else}}  {{/if}}`
  * `{{#unless}}`
* List
  * `{{#each}}  {{/each}}  {{#each}} {{else}}  {{/each}}`
* Binding Attribute
  * `{{bind-attr src=logoUrl}}`
  * `<input type="checkbox" {{bind-attr disabled=isAdministrator}}>`
  * By default, view helpers do not accept data attributes.  one way would be to add an attribute binding on the view.
  * You can also automatically bind data attributes on the base view with the following:<br/>
      `Ember.View.reopen({
        init: function() {
           this._super();
           var self = this;
           // bind attributes beginning with 'data-'
           Em.keys(this).forEach(function(key) {
               if (key.substr(0, 5) === 'data-') {
                 self.get('attributeBindings').pushObject(key);
               }
         });
       }
     });` 
  * `<div {{bind-attr class="priority"}}>` (Ember.js dasherizing the property name)
  * `<div {{bind-attr class="isUrgent:urgent"}}>`
  * `<div {{bind-attr class="isEnabled::disabled"}}>`
  * `<div {{bind-attr class="isUrgent priority"}}>` (Multiple Classes)  
* Link
  * The `{{link-to}}` helper.
* Action
  * The `{{action}}` Helper.
  * A way to let users interact with controls.
  * `App.PostController = Ember.ObjectController.extend({
         // initial value
           isExpanded: false,
             actions: {
                 expand: function() {
                          this.set('isExpanded', true);
                  },
                  contract: function() {
                         this.set('isExpanded', false);
                 }
           }
       });`
  * If the controller does not implement a method with the same name as the action in its actions object.
  * `<button {{action "select" post on="mouseUp"}}>✓</button>` (You can specify an alternative event by using the on option.)
  * Whitelisted `allowedKeys  <div {{action 'anActionName' allowedKeys="alt"}}>`
  * Stopping event Propagation `bubbles=false <button {{action 'close' bubbles=false}}>✗</button>`   
  * Specifying `target <button {{action "select" post target=view}}>✓</button>`
* Input Helper
  * `{{input value="http://www.facebook.com"}}`
  * `{{input type="checkbox" name="isAdmin" checked=isAdmin}}`
  * `{{textarea value=name cols="80" rows="6"}}` 
* Development Helper
  * `{{log}}`
  * `{{debugger}}`
  * `templateContext/ typeOfTemplateContext`
* Rendering Helper
  * `{{partial}} `
    `<script type="text/x-handlebars" data-template-name='_author'>
       Written by {{author.firstName}} {{author.lastName}}
      </script>
      <script type="text/x-handlebars" data-template-name='post'>
      <h1>{{title}}</h1>
      <div>{{body}}</div>
      {{partial "author"}}
      </script>`
   * `{{view}}` 
     `<script type="text/x-handlebars" data-template-name='author'>
            Written by {{view.fullName}}
       </script>
       <script type="text/x-handlebars" data-template-name='post'>
          <h1>{{title}}</h1>
          <div>{{body}}</div>
          {{view "author"}}
        </script>`
     * `{{render}}` Two parameters<br>
        * The first parameter describes the context to be setup.
        * The optional second parameter is a model, which will be passed to the controller if provided.




 
* Custom Helper
<br/>
**ROUTING**<br/>

**COMPONENTS** <br/>

**CONTROLLERS**<br/>

**MODELS**<br/>

**VIEWS**<br/>

**ENUMERABLES** <br/>

**TESTING**<br/>


###Starter kit
https://github.com/emberjs/starter-kit/archive/v1.9.1.zip

###Tools
[Ember Inspector (Chrome)](https://chrome.google.com/webstore/detail/emberinspector/bmdblncegkenkacieihfhpjfppoconhi?hl=en)<br/>
[Ember Inspector (Firefox)](https://addons.mozilla.org/en-US/firefox/addon/ember-inspector/)

###Links

[Ember in Action](https://www.youtube.com/watch?v=0Rf4mLUxW-g&index=17&list=PLRhpy7_SzbDdRQdAfUw5Otqzf72CKkvgj) <br/>
http://emberwatch.com/<br/>
http://www.toptal.com/javascript/a-step-by-step-guide-to-building-your-first-ember-js-app<br/>
http://bigemployee.com/9-things-you-should-know-before-starting-your-next-ember-js-and-ember-data-application/<br/>
https://kerricklong.com/articles/why-ember-js-rocks.html<br/>
http://hashrocket.com/blog/posts/ember-routing-the-when-and-why-of-nesting

###Social Network/ Blogs

[@emberjs](https://twitter.com/emberjs)<br/>
[@tomdale](https://twitter.com/tomdale)<br/>
http://tomdale.net/<br/>

###Books
Larger Cover Building Web Apps with Ember.js <br/>
Instant Ember.js Application Development How-to

##Forum
[http://discuss.emberjs.com/](http://discuss.emberjs.com/)
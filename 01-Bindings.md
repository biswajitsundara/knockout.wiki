## The Code

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Knockout Demo</title>
    <script type="text/javascript" src="lib/knockout-3.5.1.js"></script>
  </head>
  <body>
    <!-- This is the View (UI)-->
    FirstName :
    <input
      type="text"
      name="txtFirstName"
      data-bind="value:FirstName"
    /><br /><br />
    LastName:
    <input type="text" name="txtLastName" data-bind="value:LastName" /><br />

    <h2>Hello <span data-bind="text:FullName"></span></h2>

    <!-- This is the View Model -->
    <script>
      let nameViewModel = function (fname, lname) {
        this.FirstName = ko.observable(fname);
        this.LastName = ko.observable(lname);

        this.FullName = ko.computed(function () {
          return this.FirstName() + " " + this.LastName();
        }, this);
      };

      //This view & view model are bound together
      ko.applyBindings(new nameViewModel("Biswajit", "Sundara"));
    </script>
  </body>
</html>
```

## Explanation
* We need to include the `knockout.js` script
* `ko` is the global knockout object and using that we can access all the knock out methods
* Here the two way data binding is established. So as soon as we change the value in the input boxes, it will reflect within the span tag
* `data-bind` is the property through which we can connect the html elements with the view model property
* Observable means it will watch out for the changes, as soon as there's a change, it will read that
* We have used `ko.computed` function because we are computing the full name
* We have added a `this` at the end of the `ko.computed` function because when we say `this.FirstName` it will refer to the ko.computed function
* However if we add `this` at the end, it will refer outside. This is the `closure` concept.
* In apply bindings, we have created a new instance of the view model.  
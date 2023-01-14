The knockout can update UI automatically whenever the view model changes using observables. 

## The code
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Knockout Demo</title>
    <script type="text/javascript" src="lib/knockout-3.5.1.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>

    <script>
      $(document).ready(function () {
        $("#showButton").click(function () {
          alert(accView.Id + " " + accView.Balance());
        });

        $("#depositButton").click(function () {
          accView.Balance(
            accView.Balance() + Number($("#txtDepositAmount").val())
          );
        });
      });
    </script>
  </head>
  <body>
    <!-- This is the View (UI)-->
    <h2>Account Details</h2>
    Id : <span data-bind="text:Id"></span><br />
    Name: <span data-bind="text:Name"></span><br />
    Balance: <span data-bind="text:Balance"></span><br />

    <br /><input type="button" id="showButton" value="showDetails" />

    <br /><br />Amount: <input type="text" id="txtDepositAmount" />
    <input type="button" id="depositButton" value="Deposit" />

    <br /><br />New Balance: <input type="text" data-bind="value:Balance" />

    <!-- This is the View Model -->
    <script>
      //This is the model
      function Account(id, name, balance) {
        this.Id = id;
        this.Name = name;
        this.Balance = balance;
      }

      function AccountViewModel(acc) {
        this.Id = acc.Id;
        this.Name = acc.Name;
        this.Balance = ko.observable(acc.Balance);
      }

      let acc = new Account(123, "Biswajit", 12000);
      let accView = new AccountViewModel(acc);

      //This view & view model are bound together
      ko.applyBindings(accView);
    </script>
  </body>
</html>

```
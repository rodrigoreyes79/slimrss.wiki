* Use a Controller. Place your logic there. No knockout or DOM specific code should appear here.
* Your ViewModel should contain all knockout or DOM specific code.
* Your ViewModel it a State Machine. Do not expose its innerworkings but allow external classes to interact with it through state changing methods.
* Your View should interact with your ViewModel through observables as much as possible.
* Your View should interact with your Controller through events. Use EventHub to simplify.
### Version 0.2
* **Use a Controller**. Place your logic there. No knockout or DOM specific code should appear here (the only exception being triggers that may receive observables, but those should extract the information before calling the logic methods).
* **Your ViewModel is a State Machine**. As much as possible do not expose its innerworkings (Ex. Observables) but allow external classes to interact with it through state changing methods.
* **Your View should interact with your Controller through events**. Use EventHub class to simplify this interaction.
* **Controller triggers should call controller logic**. Controller logic should not handle knockout observables but regular objects. 
* Your ViewModel should contain all knockout or DOM specific code.
* Your View should interact with your ViewModel through observables as much as possible.
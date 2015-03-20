# CommonJS
The CommonJS module proposal specifies a simple API for declaring modules server-side and unlike AMD attempts to cover a broader set of concerns such as io, file-system, promises and more. **CommonJS** is the preferred pattern for essentially all types of JavaScript modules including model constructors, view models, and KnockoutJS components.

**Code Example**

The following is a sample constructor definition using CommonJS.

    function SampleModel() {
        if (!(this instanceof InventoryMovementsViewModel)) return new InventoryMovementsViewModel();

        var model = this;

        model.isLoading = ko.observable(false);
        model.items = ko.observableArray([]);

        model.saveCommand = ko.asyncCommand({
            execute: function (complete) {
                // ... 
            },
            canExecute: function(isExecuting) {
                // ...
            }
        });
    }

    module.exports = SampleModel;

Consumption of the exported module:

    // access the SampleModel module
    var model = require("./SampleModel");
    
    function SampleViewModel() {
        var self = this;

        // construct a new SampleModel instance
        this.model = new model();

        // other view model members and functionality
    }

    module.exports = SampleViewModel;
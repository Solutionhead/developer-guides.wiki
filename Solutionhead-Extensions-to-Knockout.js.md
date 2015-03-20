# Custom Observables
## observableWithLookup
`Depends on knockout.3.2`

The purpose of this knockout extension is to simplify the binding of select lists that have an `options` property which is asynchronously loaded. 

**Scenario**

Consider the following `select` binding:

``<select data-bind="value: selectedValue, options: selectOptions" />``

In the event that the view model data is loaded asynchronously via two separate functions: one to get the view model data and another to get the select list options data. This introduces a potential race condition in which there stands a chance that `selectOptions` value will not have been bound to the `options` property of the `select` element when the `value` binding is set. When this occurs, the value of `selectedValue` will be lost.

The `observableWithLookup` custom observable simplifies this scenario by holding onto the initially assigned value until after the associated observable array receives it's values.

### Basic Example

View Model with `observableWithLookup` property:

    var productOptions = ko.observableArray([]);
    var model = {
        product = ko.observableWithLookup({
            value: initialValue,
            lookupOptions: productOptions,
        });
    }

    module.exports = model;

    function loadProductOptionsAsync() {
        // async load routine here
    }

View 

    <select data-bind="value: product, options: product.options" />

###Parameters
* `value` the value used to initialize the underlying observable object
* `lookupOptions` the associated lookup values. Should be an `array` or `ko.observableArray`. `ko.observableArray` is required to enable the assignment of `value` to be deferred.
* `keyDelegate` an optional function to return the key property of the `lookupOptions` members. If the `optionsValue` binding is used on the select element, this function should return the same property as that specified by the `optionsValue` binding.
* `displayProjector` an optional function which will project the selected value to the desired display value. This function is used by the `display` exported property to simplify the display of a selected object. If the `optionsText` binding is used on the select element, this function will likely return the same property as that specified by the `optionsText` binding.
* `displayDefaultValue` an optional configuration to enable a default display value to be returned by the `display` member when `value` is undefined.

###Exports
A single `ko.observable` object is returned with the following properties attached:
* `display` - a `ko.pureComputed` observable used for simplifying the display representation of the current value. Used in conjunction with the `displayProjector` configuration parameter.
* `options` - direct access to the `lookupOptions` object passed in as the configuration parameter; typically used for the `options` binding on the view as seen above.
* `keyValue` - a `ko.pureComputed` object which returns the key value of the currently selected value. Used in conjunction with the `keyDelegate` configuration parameter. If the observable value is an object, this member is useful for getting the key value of the object without the need to duplicate the logic elsewhere. 
* `lookup` - a helper function for finding the associated `lookupOptions` member. Accepts either a primitive key value or an object. Depends on the `keyDelegate` configuration option.
* `dispose` - function to cleanup the memory used by the module. Call dispose from the consuming object when the consuming object is going out of scope.

###Notes
* If the observable array already has values when the `observableWithLookup` is instantiated, then the value is instantly set.
* **Be sure to clean up after yourself! Remember to call `dispose` on the resulting observable object.**

## numericObservable

## dateObservable

# PagedDataHelper


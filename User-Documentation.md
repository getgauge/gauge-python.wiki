# Gauge Python
Python language runner for Gauge

Following is the documentation for different features present in Gauge-Python

* __Defining a step__: 

```
from getgauge.python import step

@step("The word <word> has <number> vowels.")
def hello(a, b):
    print ("The word {} has {} vowels.".format(a, b))

```

* __Defining Hooks__: 
    * `before_step`
    
    * `after_step`
     
    * `before_scenario`
     
    * `after_scenario`
     
    * `before_spec`
     
    * `after_spec`
     
    * `before_suite`
     
    * `after_suite` 
    
    ```
    from getgauge.python import before_step, after_scenario
    
    @before_step
    def before_step_hook():
        print DataStoreFactory.get_scenario_data_store().get("scenario")
        print ("after scenario hook")
        Messages.write_message("After scenario")
    
    # with tags
    @after_scenario("<hello> and <hi>")
    def after_scenario_hook():
        print ("after scenario hook with tag")
        Messages.write_message("Before scenario")
    ```
   
* __Data Stores__:
    * Scenario Data Store
        
    * Spec Data Store
    
    * Suite Data Store
    
    ```
    
        from getgauge.python import DataStoreFactory
        
        DataStoreFactory.get_scenario_data_store().put("hello", 'world')
        DataStoreFactory.get_scenario_data_store().get("hello")
        DataStoreFactory.get_spec_data_store().put("hello", 'world')
        DataStoreFactory.get_spec_data_store().get("hello")
        DataStoreFactory.get_suite_data_store().put("hello", 'world')
        DataStoreFactory.get_suite_data_store().get("hello")
        
    
    ```

* __Custom messages to report__:

    ```
    from getgauge.python import Messages
    
    Messages.write_message("After scenario")
    ```
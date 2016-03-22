# Gauge Python
Python language runner for Gauge

#### Install
````
gauge --install python
pip install getgauge
````

* __Installing specific version__
    ```
    gauge --install python --plugin-version 0.0.1
    pip install getgauge
    ```

* __Offline installation__
    Download the plugin from [Releases](https://github.com/kashishm/gauge-python/releases)
    ```
    gauge --install python --file gauge-python-0.0.1.zip
    pip install getgauge
    ```

> Note: For Python 3 use, `pip install getgauge>=0.1.0` and for Python 2, use `pip install getguage<=0.0.3`.

__Following is the documentation for different features present in Gauge-Python__

* __Usage__: If you are new to Gauge, please consult the [Gauge documentation](http://getgauge.io/documentation/user/current/) to know about how Gauge works.

    To initialize a project with gauge-python, in an empty directory run:

    ```sh
    $ gauge --init python
    ```

    Run specs:

    ```sh
    $ gauge specs/
    ```

* __Defining a step__: 

    ```
    from getgauge.python import step

    @step("The word <word> has <number> vowels.")
    def hello(a, b):
        print ("The word {} has {} vowels.".format(a, b))

    ```

* __Multiple step names__: To implement the same function for multiple step names (aka, step aliases), pass an `array` of `strings` as the first argument to `@step()`. For example:

    ```
    from getgauge.python import step

    @step(["Create a user <username>", "Create another user <username>"])
    def hello(a):
        print ("create {}.".format(a))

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
    @after_scenario("<hello> and <hi> or not <hey>")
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
        
        DataStoreFactory.scenario_data_store().put("hello", 'world')
        DataStoreFactory.scenario_data_store().get("hello")
        DataStoreFactory.spec_data_store().put("hello", 'world')
        DataStoreFactory.spec_data_store().get("hello")
        DataStoreFactory.suite_data_store().put("hello", 'world')
        DataStoreFactory.suite_data_store().get("hello")
    ```

* __Custom messages to report__:

    ```
    from getgauge.python import Messages
    
    Messages.write_message("After scenario")
    ```

* __Refactoring__:

    `gauge-python` supports refactoring your specifications and step implementations. Refactoring can be done     using the following command signature:

    ```sh
    $ gauge --refactor "Existing step text" "New step text"
    ```

    The python runner plugin will alter the step text in the step decorator and function signature.

* __Debugging__:
    Gauge-Python supports debugging your test implementation code using [pbd](https://docs.python.org/2/library/pdb.html).

    ```
    import pdb
    ```
    The typical usage to break into the debugger from a running program is to insert

    ```
    pdb.set_trace()
    ```
    Execution will stop where it finds the above statement and you can debug.

* __Custom screenshot hook__:
    You can specify a custom function to grab a screenshot on step failure. By default, gauge-python takes screenshot of the current screen using the gauge_screenshot binary.

    Use screenshot decorator on the custom screenshot function and it should return a base64 encoded string of the image data that gauge-python will use as image content on failure.

    ```
    @screenshot
    def take_screenshot():
        return "base64encodedstring"
    ```
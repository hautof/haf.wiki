### HAF now support 4 functions to rewrite in plugin 

#### 1, add_option

- 1) where is ?
> this function is the cmd options plus, run it before haf-program parse the cmd options

```python
    # in main.py, running before the arg_program.parse_args()
    plugin_manager.add_options(sub_run_arg_program)
    args = arg_program.parse_args()
```
#### 2, load_from_file
- 1) where is ?
> this function is load case from file, running in loader

```python
    # in loader.py, running after the ```1```
    file_name = temp.get("file_name")
    logger.debug(f"file_name = {file_name}", __name__)
    inputs = plugin_manager.load_from_file(file_name)
```

#### 3, publish_to_sql
- 1) where is ?
> this function is publish the result to the database, after all cases done

```python
    # in recorder.py, running after the all cases done
    def publish_to_mysql(self):
        '''
        publish results to mysql database
        '''
        logger.info("publish result to sql", __name__)
        plugin_manager.publish_to_sql(self.args, self.results)

```

#### 4, start_web_server
- 1) where is ?
> this function is start the web server during the case running

```python
    # in program.py, running at the haf start
    def _start_web_server(self, args):
        plugin_manager.start_web_server(args, self.bus_client)
```


### How to write an plugin by using the pluggy

> pluggy is using the setup.py to import the plugin to the haf main program

- 1) first of all, looking at the ```hafsqlpublish``` setup.py file

```python
    setup(
        entry_points={"haf": ["hafsqlpublish=hafsqlpublish"]},
        py_modules=["hafsqlpublish"],
    )
```

- 2) the **entry_points** is the key to make haf main program find the plugin who has the entry_points

- 3) on the module's ```__init__.py```

```python

from hafsqlpublish.publish import Publish
import haf

@haf.hookimpl
def add_option(parse):
    """Here the caller expects us to return a list."""
    parse.add_argument("--sql-publish", "-sp", dest="sql_publish", default=False, type=bool,
                                     help="sql publish or not")
    parse.add_argument("--sql-publish-db", "-sp_db", dest="sql_publish_db", type=str, default="",
                                     help="sql publish db config, format like : host:port@username:password@database)")
                                             
    return parse
```

- 4) now you can using the sqlpublish in the haf main program

```python
    python -m haf run --sql-publish=true 
```


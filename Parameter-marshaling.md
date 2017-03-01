In addition to values of simple types such as strings and numbers, also structured request and body parameters can be provided using regular YAML syntax. The syntax resembles Python, and provides automatic conversion to Python data structures out of the box. However those almost always need to be converted into JSON or XML, which in turn is then URL- or Form-encoded when doing the HTTP request.

To indicate the desired output (JSON/XML), `type` and `value` are specified for a structured parameter or body:

    operations:
      test:
        label: test operation
        description: this is a test operation
        request:
        params:
        address:
          value: {"street": "Yellow brick road", "city": "Oz"} 
          type: json

 Or, a default must be given, in which case the `type` and `value` can be omitted. The default is specified thus:

    defaults:
      structured_param_type: json
      structured_body_type: json

    params:
      address:
        value: {"street": "Yellow brick road", "city": "Oz"} 
        type: json

In other words, the above YAML snippet would specify that whenever a structured parameter or body value is encountered (such as a container or mapping), it will be marshalled to json.

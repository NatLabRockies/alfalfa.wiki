This guide provides guidance on creating inputs and outputs using measures. This guide builds on the information in [Getting Started With Alfalfa Measures](https://github.com/NREL/alfalfa/wiki/Getting-Started-With-Alfalfa-Measures).

## Creating an Output Object
Output objects wrap lower level IDF Objects and provide an interface for extended functions: display names, units, associated zones, etc.

**Constructing an Output**

```ruby
output_variable # Either an Output Variable or an EMS Output Variable
output = OpenStudio::Alfalfa::Output.new(output_variable)
```

**Registering an Output**

Once an Output object is created it won't be exposed via Alfalfa until it is registered. This can be done as follows

```ruby
register_output(output)
```
You can also skip the step of constructing an output by calling `register_output` with the output variable
```ruby
register_output(output_variable)
```

## Creating an Input
Similar to `Output` objects `Input` objects wrap lower level IDF objects and add Alfalfa specific functionality.

**Constructing an Input**

```ruby 
input_variable # Either an External Interface Variable, Actuator, or Schedule
input = OpenStudio::Alfalfa::Input.new(input_variable)
```

**Registering an Input**

Once an `Input` object is created it won't be exposed via Alfalfa until it is registered. This can be done as follows

```ruby
register_input(input)
```
You can also skip the step of constructing an output by calling `register_input` with the input variable
```ruby
register_input(input_variable)
```

**Adding an Enable to an Input**

An enabled input consists of two inputs. One of which conveys the value from Alfalfa, the other reports whether or not the value is currently set in Alfalfa (1 if set, 0 if unset). This is useful for actuators which need `Null` to be written to them in order to not override the model logic.

This can be done 
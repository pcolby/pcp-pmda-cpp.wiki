# Preprocess Macros

The PMDA++ library supports a number of preprocessor macros that may be defined to alter the library's behaviour.

#### PCP_CPP_DEBUG_COMMAND_LINE_OPTIONS

If the PCP_CPP_DEBUG_COMMAND_LINE_OPTIONS macro is defined, the library will log the state of parsed command line options. As the name implies, this is for debugging only, but can be very helpful when overriding `pcp::pmda::parse_command_line`.

#### PCP_CPP_NAMESPACE

By default, all PMDA++ classes are contained within the `pcp` namespace, for example the `pcp::pmda` class. The `PCP_CPP_NAMESPACE` macro may optionally be set to the name of an additional namespace to wrap all PMDA++ classes.

For example:
```c++
#define PCP_CPP_NAMESPACE my_custom_namespace
#include <pcp-cpp/pmda.hpp>
    
class MyPMDA : public my_custom_namespace::pcp::pmda {

}
```

#### PCP_CPP_NO_BOOST
#### PCP_CPP_NO_METRIC_RANGE_CHECKS
#### PCP_CPP_PMDA_INTERFACE_VERSION
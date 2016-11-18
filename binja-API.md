# C++ examples
* need a tutorial for mixing C++ and python
* is main for running cmdline? or is it plugin's entry point?
```
https://github.com/bambu/binaryninja-api/tree/5a42aec73a77a3a54baf054cde9047533709be31/examples
```

# C++ plugin entrypoint example
```
// https://github.com/bambu/binaryninja-api/blob/5a42aec73a77a3a54baf054cde9047533709be31/examples/breakpoint/src/breakpoint.cpp

void write_breakpoint(BinaryNinja::BinaryView *view, uint64_t start, uint64_t length){
        // code be here
}

extern "C" {
	BINARYNINJAPLUGIN bool CorePluginInit(){
        // Register the plugin with Binary Ninja
        PluginCommand::RegisterForRange("Convert to breakpoint",
                                        "Fill region with breakpoint instructions.",
                                        &write_breakpoint);
		return true;
	}
}
```

# how is plugin loaded?
* shared object?
* plugin.json?? - what does this do?
# Safe #

```
#!text

--excludeMembers  <arg>    Exclude members from verification (default: '').
                           Is applied after the include pattern.
                           (default = )
--includeMembers  <arg>    Include members in verification (default: '*').
                           Wildcard characters are '?' and '*'.
                           (default = .*)
--tempDirectory  <arg>     Path to which all temporary data will be written
                           (default: ./tmp) (default = ./tmp)
--timeout  <arg>           Time out after approx. n seconds. The timeout is
                           for the whole verification, not per method or
                           proof obligation (default: 0, i.e., no timeout).
                           (default = 0)
--z3Args  <arg>...         Command-line arguments which should be forwarded
                           to Z3. The expected format is "<opt> <opt> ...
                           <opt>", including the quotation marks.
--z3ConfigArgs  <arg>...   Configuration options which should be forwarded
                           to Z3. The expected format is "<key>=<val>
                           <key>=<val> ... <key>=<val>", including the
                           quotation marks. The configuration options given
                           here will override those from Silicon's Z3
                           preamble.
--z3Exe  <arg>             Z3 executable. The environment variable Z3_EXE
                           can also be used to specify the path of the
                           executable.
--z3LogFile  <arg>         Log file containing the interaction with Z3
                           (default: <tempDirectory>/logfile.smt2)
                           (default = DefaultValue(logfile.smt2))
--help                     Show help message
```

# Experimental command-line options #

```
#!text

--disableFunctionApplicationCaching     Disable caching of evaluated
                                        function bodies and/or
                                        postconditions. Caching results in
                                        incompletenesses, but is usually
                                        faster.
--disableShortCircuitingEvaluations     Disable short-circuiting evaluation
                                        of AND, OR. If disabled, evaluating
                                        e.g., i > 0 && f(i), will fail if
                                        f's precondition requires i > 0.
--disableSnapshotCaching                Disable caching of snapshot symbols.
                                        Caching reduces the number of
                                        symbols the prover has to work with.
--disableSubsumption                    Don't add assumptions gained by
                                        verifying an assert statement
-Llogger=level [logger=level]...        Set level of certain internal
                                        loggers
--logLevel  <arg>                       One of the log levels ALL, TRACE,
                                        DEBUG, INFO, WARN, ERROR, OFF
                                        (default: OFF) (default = OFF)
--recursivePredicateUnfoldings  <arg>   Evaluate n unfolding expressions in
                                        the body of predicates that
                                        (transitively) unfold other
                                        instances of themselves (default: 1)
                                        (default = 1)
--showStatistics  <arg>...              Show some statistics about the
                                        verification. Options are 'stdio'
                                        and 'file=<path\to\statistics.json>'
```

# Additional information #

Depending on the used shell (e.g. Windows CMD, bash, ...), passing arguments to `--z3Args` and `--z3ConfigArgs` can be tricky because of the mandatory quotation marks (`"`) that must surround the argument.

* Windows CMD: try `--z3Args "\"-smt2 -t:500\""`,  
  or `--z3ConfigArgs "\"smt.macro_finder=true smt.arith.nl.gb=false\""`

* Sbt console: try `--z3Args "\\\"-smt2 -t:500\\\""`,  
  or `--z3ConfigArgs "\\\"smt.macro_finder=true smt.arith.nl.gb=false\\\""`

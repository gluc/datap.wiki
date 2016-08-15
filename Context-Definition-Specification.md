-   [Preliminary Remarks](#preliminary-remarks)
    -   [Document Version](#document-version)
    -   [Introduction](#introduction)
        -   [datap context](#datap-context)
        -   [R functions](#r-functions)
        -   [datap interpreter](#datap-interpreter)
        -   [R code to access data](#r-code-to-access-data)
    -   [Syntax Description Conventions](#syntax-description-conventions)
-   [datap Syntax](#datap-syntax)
    -   [*context*](#context)
    -   [*variables*](#variables)
    -   [*reference*](#reference)
        -   [*variable* and *parameter* reference](#variable-and-parameter-reference)
        -   [special reference](#special-reference)
            -   [*`$inflow`*](#inflow)
            -   [*`$joint`*](#joint)
            -   [*`$context`*](#context-1)
    -   [*attributes*](#attributes)
    -   [*function*](#function)
        -   [Definition](#definition)
        -   [Syntax](#syntax)
        -   [Package Reference](#package-reference)
        -   [Execution Time](#execution-time)
    -   [Joints](#joints)
        -   [*structure*](#structure)
        -   [*tap*](#tap)
            -   [*parameters*](#parameters)
        -   [*processor*](#processor)
        -   [*error* and *warning*](#error-and-warning)
        -   [*factory*](#factory)
        -   [*pipe*](#pipe)
        -   [*junction*](#junction)
        -   [*module*](#module)
-   [Example](#example)

> “If I could do it all again, I'd be a plumber.”
>
> -- <cite>Albert Einstein</cite>

Preliminary Remarks
===================

Document Version
----------------

-   datap version: 0.1
-   Document Version: 0.1
-   Date: 2016-04-21
-   License:

Introduction
------------

datap is a lightweight DSL (Domain Specific Language) to define configurable, modular, and re-usable data processes for use in the R programming language. use datap contexts to acquire, pre-process, quality-assure, merge and cache any data, of any shape, from any source. Organise your data hierarchically, and access it with a simple, standard api.

In practice, each datap setup will consist of the following elements:

1.  A **datap context**
2.  R functions (from R packages, or also your own)
3.  The **datap interpreter**, i.e. te R datap package
4.  Your R code with which you access your data, by calling API function on the datap interpreter

Event though this document is about the first part mainly (the datap context file definition), let us briefly illustrate what is behind each of the three elements.

### datap context

Each context is defined in in a yaml file and contains a series of hierarchically organised **taps**. Each tap represents a specific dataset. Below a tap, you define the data source and pre-processing steps.

Consider the following, very simple context that is provided with the datap package as *context2.yaml*:

    #simple context
    stocks:
      type: structure
      Apple:
        type: tap
        download:
          type: processor
          function: Quandl::Quandl(code = 'YAHOO/AAPL', type = 'xts')
      Tesla:
        type: tap
        attributes:
          long-name: Tesla Stock
        pipe:
          type: pipe
          backfill:
            type: processor
            function: zoo::na.locf($inflow)
          Regularize:
            type: processor
            function: Regularize(xts = $inflow)
          download:
            type: processor
            function: Quandl::Quandl(code = 'YAHOO/TSLA', type = 'xts')
    indices:
      type: structure
      S&P500:
        type: tap
        attributes:
          long-name: Standard and Poors 500 Index
        download:
          type: processor
          function: quantmod::getSymbols(Symbols = '^GSPC', auto.assign = FALSE)

It defines three taps (Apple, Tesla, and S&P500), and organises stocks and indices neatly in a hierarchical structure.

### R functions

The R functions do the actual units of work of the pre-processing steps defined in (1), like e.g. downloading data from the internet (or from a file, database, or in-memory cache), data cleaning, merging, etc. The packages are typically datap-agnostic.

### datap interpreter

The interpreter parses the datap context, and maps pre-processing steps defined in (1) to actual library functions available in (2).

Once you have the datap package installed, you can load the context into memory using the `datap::Load` function:

``` r
library(datap)
filePath <- system.file("extdata", "context2.yaml", package="datap")
context <- Load(filePath)
```

The context can be printed:

``` r
context
```

    ##        levelName
    ## 1 context       
    ## 2  ¦--stocks    
    ## 3  ¦   ¦--Apple 
    ## 4  ¦   °--Tesla 
    ## 5  °--indices   
    ## 6      °--S&P500

### R code to access data

Once your context is loaded into memory, you get - for each tap - an R function that can be called to access a data set. You can then directly navigate to a tap and fetch the data set:

``` r
teslaBars <- context$stocks$Tesla$tap()
head(teslaBars)
```

    ##             Open  High   Low Close   Volume Adjusted.Close
    ## 2010-06-29 19.00 25.00 17.54 23.89 18766300          23.89
    ## 2010-06-30 25.79 30.42 23.30 23.83 17187100          23.83
    ## 2010-07-01 25.00 25.92 20.27 21.96  8218800          21.96
    ## 2010-07-02 23.00 23.10 18.71 19.20  5139800          19.20
    ## 2010-07-03 23.00 23.10 18.71 19.20  5139800          19.20
    ## 2010-07-04 23.00 23.10 18.71 19.20  5139800          19.20

For the user of the context, it is completely transparent where the data is coming from and how it is pre-processed. For example, the S&P500 index is downloaded from Yahoo finance and not from Quandl. Yet, the user accesses the dataset in exactly the same way:

``` r
spx <- context$indices$`S&P500`$tap()
head(spx$GSPC.Open)
```

    ##            GSPC.Open
    ## 2007-01-03   1418.03
    ## 2007-01-04   1416.60
    ## 2007-01-05   1418.34
    ## 2007-01-08   1409.26
    ## 2007-01-09   1412.84
    ## 2007-01-10   1408.70

However, in a real world scenario additional pre-processing steps are necessary if you want to make sure that the structure of the data is also the same for datasets from different sources.

In general, however, your data can be anything, and it can come from any source (the internet, a file, from memory, by calling an R function, or generated on the fly by your context, etc.).

Syntax Description Conventions
------------------------------

In this document, the datap syntax is described using the following conventions:

-   `>`: a reference to a specific datap element
-   `[]`: optional elements
-   `@`: replace the following string with an appropriate name
-   `n*`: repeat the following element n times, where n can be any positive number
-   `|`: or

datap Syntax
============

*context*
---------

A datap [`>context`](#context) is defined in a single YAML document. A YAML document can contain at most one [`>context`](#context).

A [`>context`](#context) spans a tree whose nodes are each one the following types of *joints*:

-   [`>tap`](#tap): entry point to data, can have parameters
-   flow control:
    -   [`>pipe`](#pipe): combine joints serially
    -   [`>junction`](#junction): merge multiple sub-joints into one
-   [`>processor`](#processor): unit of work (data acquisition and pre-processing)
-   error handling:
    -   [`>warning`](#warning)
    -   [`>error`](#error)
-   [`>module`](#module): define re-usable pipes
-   [`>structure`](#structure): organise taps into hierarchies

Each joint consists of the following:

1.  a mandatory *type* (tap, structure, pipe, junction, processor, warning, error)
2.  named elements, namely (depending on the [`>joint`](#Joints) type);
    -   [`>attributes`](#attributes)
    -   [`>variables`](#variables)
    -   [`>parameters`](#parameters)
    -   [`>function`](#function)
    -   [`>condition`](#condition)

3.  other, nested [`>joints`](#Joints)

The flow of data is from leafs towards the root, and ends at a [`>tap`](#tap). Thus, each sub-tree below a [`>tap`](#tap) defines the processing steps of a [`>tap`](#tap). In line with data flow, we use the term *upstream* to denote joints that are processed before a given joint. We use *downstream* to denote joints that are processed after a given joint.

*variables*
-----------

Variables can be defined in a [`>structure`](#structure), [`>tap`](#tap), [`>pipe`](#pipe), and [`>junction`](#junction).

A [`>variables`](#variables) section is an *associative list*, called "variables". Each variable is an entry in that list, with the *key* defining the variable *name*, and the *value* defining the variable *value*:

    >structure|>tap|>pipe|>junction
      variables:
        n* $variableName: $value

The names of *[special references](#special-reference)* cannot be used as variable name (namely: "inflow", "joint", "context").

The *scope* of a variable is the sub-tree spanned by the joint in which the variable is defined. A variable value can be overwritten by an upstream joint.

Example:

``` yaml
Closing Prices:
  type: structure
  variables:
    series: Close
    startDate: 2000-01-01
```

*reference*
-----------

### *variable* and *parameter* reference

A [`>reference`](#reference) has an *`$`* prefix, and refers to a downstream [`>variable`](#variables), a [`>parameter`](#parameters), or a [`>special  reference`](#special-reference).

You can use a [`>reference`](#reference) in a [`>parameter`](#parameters) or in a [`>variable`](#variables).

    >parameters|>variables:
      $name: $@variableReferenceName

For example:

``` yaml
AAPL:
  type: tap
  variables:
    #variable reference
    #maxNaRatioDefault must be defined upstream
    maxNaRatio: $maxNaRatioDefault
```

You can also use a [`>reference`](#reference) in a [`>function`](#function).

For example:

``` yaml
AAPL:
  type: tap
  variables:
    ticker: "'YAHOO/AAPL'"
  download:
    type: processor
    function: Quandl::Quandl(code = $ticker, type = 'xts')
```

> function|

### special reference

The following variable references can be used without defining the variables downstream:

-   [`$inflow`](#$inflow)
-   [`$joint`](#$joint)
-   [`$context`](#context)

They are *reserved words* and cannot be used as variable names.

#### *`$inflow`*

The *`$inflow`* reference refers to the output of the upstream joints. For a *pipe*, there is a single upstream joint. For a *junction*, there can be more than one. In that case, the *`$inflow`* refers to the set of upstream outputs.

Example:

``` yaml
MinLength:
  type: error
  function: MinLength
  arguments:
    timeseries: '$inflow'
    minLength: 10
```

#### *`$joint`*

The *`$joint`* reference refers to the upstream joints. This is particularly useful in connection with *[factory](#factory)* joints.

Example:

``` yaml
Cache:
  type: factory
  function: Cache
  arguments:
    f: '$joint'
    timeout: 3600
```

#### *`$context`*

The *`$context`* reference refers to its surrounding [`>context`](#context).

It is useful to source data from within a [`>context`](#context), and to re-use it as an input into another [`>tap`](#tap).

For example:

``` yaml
Tap:
  type: processor
  function: Tap
  arguments:
    context: '$context'
    tapPath: 'Closing Prices/Indices/SPX'
```

*attributes*
------------

Attributes can contain information and/or meta data that is not part of the datap processing. For example, for each data series you can store a long name, description, etc. The datap interpreter then provide additional functionality, e.g. to find a [`>tap`](#tap) by attribute.

    >pipe|>junction|>processor|>factory|>warning|>error|>structure
      attributes:
        n* @attributeName: @value

*function*
----------

### Definition

Functions are mapped to normal R functions.

In case of a [`>processor`](#processor), the function actually does the unit of work and passes on the result to the downstream joint.

In case of an [`>error`](#error), or [`>warning`](#warning), the function contains the logic to test for the error condition.

In case of an [`>attribute`](#attribute), [`>variable`](#variable) or [`>parameter`](#parameter) the function

    >processor|>error|>warning
      function: @functionName(n* arg1 [= @default1])

and

    >attribute|>variable|>parameter
      @name: @functionName(n* arg1 [= @default1])

### Syntax

The function syntax is similar to R, with a few differences:

1.  datap variables can be used, but they must be referenced using '$'. e.g. `sum(2, $param1)`
2.  eclipsis (three dots / ...) are not supported

However, you may nest functions, e.g. `sum(2, sum(3, 5))`, or `sum(seq(1, 10))`. You may also use named parameters, e.g. `sum(2, 3, na.rm = TRUE)`.

### Package Reference

You can use package notation to refer to a function in a package. For example:

    Fill NAs:
      type: processor
      function: zoo::na.locf($inflow)

### Execution Time

By default, functions are executed on *tap time*, i.e. when a user calls a tap. However, you may provide the interpreter with a directive to execute the function already at *build time*, i.e. when reading the context file and creating the context. This is defined by a `.` preceding the function name.

For example, the following variable takes on a new value each time the downstream tap is called:

    variables:
      time: Sys.time()

To avoid that, you can use the dot-directive:

    variables:
      time: .Sys.time()

However, if the function expression contains references to elements that are available at tap time only, then the dot-directive is ignored. For example:

    MyStructure:
      type: structure
      variables:
        time: Sys.time()
      Substructure:
        type: structure
        variables:
          # $time cannot be resolved at build time, so . is
          # ignored and the execution time is tap
          yesterday: .subtract($time, -24*60*60)

Joints
------

Joints are the building blocks of any datap context, as explained in the *[Context](#context)* section.

### *structure*

[`>structure`](#structure) joints fulfil two purposes:

-   they define a hierarchy of other joints, especially [`>tap`](#tap)
-   they provide a scope to [`>variables`](#variables)

In terms of data processing, structures are of no relevance.

    [>structure]
      @structureName:
        type: structure
        [>attributes]
        [>variables]
        n* >structure|>tap

> Consequentially:
>
> -   a structure may never be upstream from a [`>tap`](#tap)
> -   a structure has no other recognizable type declaration than being a named associative list. Thus, any named associative list inside a structure is itself a structure.
> -   a pipe may be defined directly on a structure, without a tap. Such a pipe will not be accessible through the context, and its only purpose is to define a re-usable module

### *tap*

A [`>tap`](#tap) defines an entry point to specific data, within a context.

> Conceptually, you can think of a tap as a public function: when you open a tap (think "call the function"), data pours out (think: "data is returned as an output/return value").

    [>structure]
      @tapName:
        type: tap
        [>attributes]
        [>variables]
        [>parameters]
        >pipe|>junction|>processor

> There are only [`>structure`](#structure) joints downstream from a tap. There are no other [`>tap`](#tap) joints upstream from a tap.

#### *parameters*

A [`>tap`](#tap) may have 0 to n [`>parameters`](#parameters), allowing the caller of the tap to provide tap arguments.

By default, when you define a [`>tap`](#tap) in a [`>context`](#context), all non-resolved upstream function parameters are added as [`>parameter`](#parameters) to the [`>tap`](#tap).

However, you may also wish to define [`>parameters`](#parameters) explicitly, mainly for the following reasons:

-   to define the order of the parameters
-   to provide default arguments for parameters

<!-- -->

    >tap
      parameters:
        n* $parameterName: [$defaultArgument]

For example:

``` yaml
AAPL: #tap name
  type: tap
  parameters:
    startDate: 2000-01-01
    endDate: Sys.Date()
    includeWeekends:
```

### *processor*

Processors are the work-horse of a [`>tap`](#tap). Each [`>processor`](#processor) defines a unit of work, such as data acquisition, cleaning, or other forms of pre-processing.

    [>structure]
      @tapName:
        type: tap
        [>attributes]
        [>variables]
        [>parameters]
        >pipe|>junction|>processor

### *error* and *warning*

[`>error`](#error) and [`>warning`](#warning) joints allow testing the results of the upstream [`>processor`](#processor) joint.

[`>error`](#error) and [`>warning`](#warning) joints are pass-through: the downstream $inflow and $joint variable references the joint's upstream joint.

An [`>error`](#error) condition is a directive to the interpreter to stop execution and display an error message. A [`>warning`](#warning) condition is a directive to continue execution, and display a warning message.

    >pipe
      @errorName:
        type: error
        [>attributes]
        >function

    >pipe
      @warningName:
        type: warning
        [>attributes]
        >function

Example:

``` yaml
MinLength:
  type: error
  function: MinLength
  arguments:
    timeseries: '$inflow'
    minLength: 10
```

### *factory*

[`>factory`](#factory) adds functional programming elements to datap.

A [`>factory`](#factory) is similar to a [`>processor`](#processor). The difference is that:

1.  a factory's [`>function`](#function) is executed only once, at [`>context`](#context) **creation time** (and not at [`>tap`](#tap) **call time**)
2.  the result of the [`>function`](#function) is expected to be itself a [`>function`](#function). That [`>function`](#function) will then be invoked at [`>tap`](#tap) call time.

<!-- -->

    NULL

Example:

``` yaml
Cache:
  type: factory
  function: Cache
  arguments:
    f: '$joint'
    timeout: 3600
```

> Interpretation: The *function* of the upstream joint is passed into the Cache function as its *f* argument. *Cache* is expected to be a function factory that returns, as an output a memoised version of $joint.

### *pipe*

A [`>pipe`](#pipe) joint lets you arrange a number of upstream joints sequentially.

    >tap|>pipe|>junction|>module
      @pipeName:
        type: pipe
        [>attributes]
        [>variables]
        n* >pipe|>junction|>processor|>warning|>error

For example, the following [`>pipe`](#pipe) first checks if the number of NAs in a series is below an inacceptable threshold (*NA Ratio*), then it backfills missing values (*Fill NAs*):

``` yaml
NA handling: &NaHandling
  type: pipe
  Fill NAs:
    type: processor
    function: zoo::na.locf
    arguments:
      object: '$inflow'
  NA Ratio:
    type: warning
    function: NaRatio
    arguments:
      timeseries: '$inflow'
      variable: '@series'
      maxRatio: '@maxNaRatio'
```

### *junction*

A [`>junction`](#junction) merges multiple upstream joints into a single stream.

Unlike the [`>pipe`](#pipe), the [`>junction`](#junction) has a [`>function`](#function), which is a directive how to merge the upstream joints.

    >pipe|>junction|>tap|>module
      @junctionName:
        type: junction
        [>attributes]
        [>variables]
        >function
        n* >pipe|>junction|>processor

### *module*

Modularization is achieved with YAML *anchors* and *references*. Modules that are not used in a tap can be put in a module section.

    [>module]
      @moduleName:
        type: module
        [>attributes]
        n* >pipe|>junction|>module

For example:

    modules:
      type: module
      #this module has no tap
      #it only serves as anchors for other taps
      NA handling: &NaHandling
        type: pipe
        Fill NAs:
          type: processor
          function: zoo::na.locf
          arguments:
            object: '$inflow'
        NA Ratio:
          type: warning
          function: NaRatio
          arguments:
            timeseries: '$inflow'
            variable: '@series'
            maxRatio: '@maxNaRatio'

Example
=======

    modules:
      type: module
      #these modules have no tap
      #they only serve as anchors for other taps
      NA handling: &NaHandling
        type: pipe
        condition: $doBackfill
        Fill NAs:
          type: processor
          function: zoo::na.locf($inflow)
        NA Ratio:
          type: warning
          function: NaRatio($inflow, $series, $maxNaRatio)
      Quandle and Yahoo download: &QYPipe
        type: pipe
        attributes:
          description: |
            This defines a reusable process
            to download prices from Quandl,
            overwrite missings with data
            from Yahoo, do NA handling and
            more. Return value: an xts object
        Cache:
          type: processor
          function: .Cache($joint, 3600)
        GetSeries:
          type: processor
          function: magrittr::use_series(a = $inflow, b = $series)
        NAs: *NaHandling
        Regularize:
            type: processor
            function: Regularize(xts = $inflow)
        Combine:
          type: junction
          function: Combine(listofxts = $inflow)
          Quandl:
            type: pipe
            MinLength:
              type: error
              function: MinLength(timeseries = $inflow, minLength = 10)
            DownloadQuandl:
              type: processor
              function: Quandl::Quandl(code = $quandlCode, type = 'xts')
          Yahoo:
            type: pipe
            MinLength:
              type: warning
              function: MinLength(timeseries = $inflow, minLength = 10)
            SetNames:
              type: processor
              function: SetNames(x = $inflow, names = c('Open', 'High', 'Low', 'Close', 'Volume', 'Adjusted Close') )
            DownloadYahoo:
              type: processor
              function: quantmod::getSymbols(Symbols = $yahooSymbol, auto.assign = FALSE)
    ## taps
    Closing Prices:
      type: structure
      variables:
        series: "'Close'"
        maxNaRatioDefault: 0.25
      Indices:
        type: structure
        SPX:
          type: tap
          attributes:
            longname: "S&P 500 daily close"
            description: |
              Quandl, fill missing values with Yahoo.
              Backfill weekends and holidays.
              Cache for an hour.
              Warn if newest value older than a day.
          parameters:
            #parameterName: defaultArgument
            dteRange: 1990-01-01/2010-01-01
            doBackfill: TRUE
          variables:
            #variableName: value
            maxNaRatio: $maxNaRatioDefault
            yahooSymbol: "'^GSPC'"
            quandlCode: "'YAHOO/INDEX_GSPC'"
          Pipe:
            type: pipe
            DateRange:
              type: processor
              function: magrittr::extract($inflow, $dteRange)
            pipe: *QYPipe
      Single Stocks:
        type: structure
        variables:
          doBackfill: FALSE
        AAPL:
          type: tap
          attributes:
            longname: "Apple"
            description: |
              Apple stock price
          variables:
            maxNaRatio: '$maxNaRatioDefault'
            yahooSymbol: "'AAPL'"
            quandlCode: "'YAHOO/AAPL'"
          pipe: *QYPipe
        MSFT:
          type: tap
          attributes:
            longname: "'Microsoft'"
          variables:
            maxNaRatio: 0.0
            yahooSymbol: "'MSFT'"
            quandlCode: "'YAHOO/MSFT'"
          pipe: *QYPipe
      Fabricated:
        type: structure
        variables:
          startDateDefault: "'1990-01-01'"
        Ones:
          type: tap
          parameters:
            startDate: $startDateDefault
            endDate: Sys.Date()
          GetOnes:
            type: processor
            function: Ones(startDate = $startDate, endDate = $endDate, colname = $series)
    Technical Indicators:
      type: structure
      MATap:
        type: tap
        attributes:
          longname: "Moving Average"
          description: |
            This demonstrates how to create
            taps based on other taps
        parameters:
          tapPath:
          periods: 10
          #...:
        pipe:
          type: pipe
          SMA:
            type: processor
            function: TTR::SMA(x = $inflow, n = $periods)
          Tap:
            type: processor
            #function: Tap(context = $context, tapPath = $tapPath, $...)
            function: identity(1)
      MA:
        type: tap
        attributes:
          longname: "Moving Average"
          description: |
            This demonstrates how to create
            taps without a data source. Use it
            as a function, with any xts as an
            input!
        parameters:
          series:
          periods: 10
        Transform:
          type: processor
          function: TTR::SMA(x = $series, n = $periods)

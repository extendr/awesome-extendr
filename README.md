# Awesome extendr


[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![Static
Badge](https://img.shields.io/badge/Last_Updated-2026--12--13-276DC2)
![Static Badge](https://img.shields.io/badge/Packages-81-276DC2)
![Static
Badge](https://img.shields.io/badge/CRAN_Downloads-1935120-276DC2)

A curated list of R packages that use
[extendr](https://extendr.github.io/). Many but not all of these are
published on [CRAN](https://cran.r-project.org/).

<details>
  <summary><a href='https://github.com/belian-earth/a5R'><strong>a5R</strong></a>: 'A5' Discrete Global Grid System</summary>
    <ul>
      <li><strong>Author:</strong> Hugh Graham</li>
      <li><strong>URL:</strong> <a href='https://github.com/belian-earth/a5R'>https://github.com/belian-earth/a5R</a></li>
      <li><strong>Description:</strong> Bindings for the "A5 geospatial index"
    <https://a5geo.org/>. 'A5' partitions the Earth's surface into
    pentagonal cells across 31 resolution levels using an equal-area
    projection onto a dodecahedron. Provides functions for indexing
    coordinates to cells, traversing the cell hierarchy, computing cell
    boundaries, and compacting/uncompacting cell sets. Powered by the
    'A5' 'Rust' crate via 'extendr'.</li>
      <li><strong>Downloads:</strong> 5959</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/geomarker-io/addr/'><strong>addr</strong></a>: Clean, Parse, Harmonize, Match, and Locate Messy Real-World US
Addresses</summary>
    <ul>
      <li><strong>Author:</strong> Cole Brokamp</li>
      <li><strong>URL:</strong> <a href='https://github.com/geomarker-io/addr/'>https://github.com/geomarker-io/addr/</a></li>
      <li><strong>Description:</strong> Cleans, parses, standardizes, matches, and locates United States
    addresses. Uses the bundled 'usaddress' Rust library
    <https://github.com/boydjohnson/usaddress-rs> to tag address components and
    construct typed vectors for address numbers, streets, and places. Supports
    staged exact and fuzzy matching, joins to reference address tables, and
    address-point matching with the National Address Database. Estimates
    geographic coordinates by interpolating along Census TIGER/Line street
    address ranges. Address vectors can be used as data-frame columns with
    standard R tools.</li>
      <li><strong>Downloads:</strong> NA</li>
    </ul>
</details>
<details>
  <summary><a href='https://yousa-mirage.github.io/r-ahocorasick/'><strong>ahocorasick</strong></a>: Fast Multi-Pattern String Matching with the 'Aho-Corasick'
Algorithm</summary>
    <ul>
      <li><strong>Author:</strong> Hao Cheng</li>
      <li><strong>URL:</strong> <a href='https://yousa-mirage.github.io/r-ahocorasick/'>https://yousa-mirage.github.io/r-ahocorasick/</a></li>
      <li><strong>Description:</strong> Provide fast multi-pattern string matching for 'R' using the
    'Aho-Corasick' algorithm, powered by the 'Rust' 'aho-corasick' crate. It
    builds reusable automatons for detecting matches, counting matches, locating
    character, extracting matched text, and replacing matches in character vectors.
    For more details on the 'Aho-Corasick' algorithm, please see
    Aho and Corasick (1975) <doi:10.1145/360825.360855>.</li>
      <li><strong>Downloads:</strong> 2698</li>
    </ul>
</details>
<details>
  <summary><a href='https://gregorlueg.github.io/annsearchR/'><strong>annsearchR</strong></a>: Fast Approximate Nearest Neighbour Search</summary>
    <ul>
      <li><strong>Author:</strong> Gregor Lueg</li>
      <li><strong>URL:</strong> <a href='https://gregorlueg.github.io/annsearchR/'>https://gregorlueg.github.io/annsearchR/</a></li>
      <li><strong>Description:</strong> 
    R interface to the Rust crate 'ann-search-rs'. Build an exact or
    approximate nearest neighbour index once, keep it in memory behind an
    'R6' object and query it as often as you like. Index types include
    hierarchical navigable small world graphs (HNSW), 'Annoy' random
    projection trees, inverted file indices (IVF), nearest neighbour descent
    (NNDescent) and 'Vamana' graphs. Multi-threaded via the Rust crate
    'Rayon', with 32-bit or 64-bit floating point storage. Methods are
    described in Malkov and Yashunin (2020) <doi:10.1109/TPAMI.2018.2889473>
    and Dong et al. (2011) <doi:10.1145/1963405.1963487>.</li>
      <li><strong>Downloads:</strong> 680</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/R-ArcGIS/arcgis/'><strong>arcgis</strong></a>: ArcGIS Location Services Meta-Package</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/R-ArcGIS/arcgis/'>https://github.com/R-ArcGIS/arcgis/</a></li>
      <li><strong>Description:</strong> Provides easy installation and loading of core ArcGIS
    location services packages 'arcgislayers', 'arcgisutils',
    'arcgisgeocode', and 'arcgisplaces'. Enabling developers to interact
    with spatial data and services from 'ArcGIS Online', 'ArcGIS
    Enterprise', and 'ArcGIS Platform'. Learn more about the 'arcgis'
    meta-package at <https://developers.arcgis.com/r-bridge/>.</li>
      <li><strong>Downloads:</strong> 19562</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/r-arcgis/arcgisgeocode'><strong>arcgisgeocode</strong></a>: A Robust Interface to ArcGIS 'Geocoding Services'</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/r-arcgis/arcgisgeocode'>https://github.com/r-arcgis/arcgisgeocode</a></li>
      <li><strong>Description:</strong> A very fast and robust interface to ArcGIS 'Geocoding
    Services'. Provides capabilities for reverse geocoding, finding
    address candidates, character-by-character search autosuggestion, and
    batch geocoding. The public 'ArcGIS World Geocoder' is accessible for
    free use via 'arcgisgeocode' for all services except batch geocoding.
    'arcgisgeocode' also integrates with 'arcgisutils' to provide access
    to custom locators or private 'ArcGIS World Geocoder' hosted on
    'ArcGIS Enterprise'. Learn more in the 'Geocode service' API reference
    <https://developers.arcgis.com/rest/geocode/api-reference/overview-world-geocoding-service.htm>.</li>
      <li><strong>Downloads:</strong> 17616</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/R-ArcGIS/arcgisplaces'><strong>arcgisplaces</strong></a>: Search for POIs using ArcGIS 'Places Service'</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/R-ArcGIS/arcgisplaces'>https://github.com/R-ArcGIS/arcgisplaces</a></li>
      <li><strong>Description:</strong> The ArcGIS 'Places service' is a ready-to-use location
    service that can search for businesses and geographic locations around
    the world. It allows you to find, locate, and discover detailed
    information about each place. Query for places near a point, within a
    bounding box, filter based on categories, or provide search text.
    'arcgisplaces' integrates with 'sf' for out of the box compatibility
    with other spatial libraries. Learn more in the 'Places service' API reference <https://developers.arcgis.com/rest/places/>.</li>
      <li><strong>Downloads:</strong> 202574</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/R-ArcGIS/arcgisutils'><strong>arcgisutils</strong></a>: R-ArcGIS Bridge Utility Functions</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/R-ArcGIS/arcgisutils'>https://github.com/R-ArcGIS/arcgisutils</a></li>
      <li><strong>Description:</strong> Developer oriented utility functions designed to be used as
    the building blocks of R packages that work with ArcGIS Location
    Services. It provides functionality for authorization, Esri JSON
    construction and parsing, as well as other utilities pertaining to
    geometry and Esri type conversions. To support 'ArcGIS Pro' users,
    authorization can be done via 'arcgisbinding'. Installation
    instructions for 'arcgisbinding' can be found at
    <https://developers.arcgis.com/r-bridge/installation/>.</li>
      <li><strong>Downloads:</strong> 41799</li>
    </ul>
</details>
<details>
  <summary><a href='https://r.esri.com/arcpbf/'><strong>arcpbf</strong></a>: Process ArcGIS Protocol Buffer FeatureCollections</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://r.esri.com/arcpbf/'>https://r.esri.com/arcpbf/</a></li>
      <li><strong>Description:</strong> Fast processing of ArcGIS FeatureCollection protocol buffers in R.
  It is designed to work seamlessly with 'httr2' and integrates with 'sf'.</li>
      <li><strong>Downloads:</strong> 30770</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/jolars/arity-r'><strong>arity</strong></a>: Format R Code with Arity</summary>
    <ul>
      <li><strong>Author:</strong> Johan Larsson</li>
      <li><strong>URL:</strong> <a href='https://github.com/jolars/arity-r'>https://github.com/jolars/arity-r</a></li>
      <li><strong>Description:</strong> Provides R bindings to the deterministic, rule-based formatter from
    'arity'. Format R source text or individual files using a style based on the
    tidyverse R style guide.</li>
      <li><strong>Downloads:</strong> 1364</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/etiennebacher/astgrepr'><strong>astgrepr</strong></a>: Parse and Manipulate R Code</summary>
    <ul>
      <li><strong>Author:</strong> Etienne Bacher</li>
      <li><strong>URL:</strong> <a href='https://github.com/etiennebacher/astgrepr'>https://github.com/etiennebacher/astgrepr</a></li>
      <li><strong>Description:</strong> Parsing R code is key to build tools such as linters and stylers.
    This package provides a binding to the 'Rust' crate 'ast-grep' so that one
    can parse and explore R code.</li>
      <li><strong>Downloads:</strong> 8849</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/kbvernon/awdb'><strong>awdb</strong></a>: Query the USDA NWCC Air and Water Database REST API</summary>
    <ul>
      <li><strong>Author:</strong> Kenneth Blake Vernon</li>
      <li><strong>URL:</strong> <a href='https://github.com/kbvernon/awdb'>https://github.com/kbvernon/awdb</a></li>
      <li><strong>Description:</strong> Query the four endpoints of the 'Air and Water Database (AWDB) REST
    API' maintained by the National Water and Climate Center (NWCC) at the 
    United States Department of Agriculture (USDA). Endpoints include data, 
    forecast, reference-data, and metadata. The package is extremely light 
    weight, with 'Rust' via 'extendr' doing most of the heavy lifting to 
    deserialize and flatten deeply nested 'JSON' responses. The AWDB can be 
    found at <https://wcc.sc.egov.usda.gov/awdbRestApi/swagger-ui/index.html>.</li>
      <li><strong>Downloads:</strong> 9359</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/extendr/b32'><strong>b32</strong></a>: Fast and Vectorized Base32 Encoding</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/extendr/b32'>https://github.com/extendr/b32</a></li>
      <li><strong>Description:</strong> Fast, dependency free, and vectorized base32 encoding and
    decoding. 'b32' supports the Crockford, Z, RFC 4648 lower, hex, and
    lower hex alphabets.</li>
      <li><strong>Downloads:</strong> 2660</li>
    </ul>
</details>
<details>
  <summary><a href='https://extendr.github.io/b64/'><strong>b64</strong></a>: Fast and Vectorized Base 64 Engine</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://extendr.github.io/b64/'>https://extendr.github.io/b64/</a></li>
      <li><strong>Description:</strong> Provides a fast, lightweight, and vectorized base 64 engine
    to encode and decode character and raw vectors as well as files stored
    on disk. Common base 64 alphabets are supported out of the box
    including the standard, URL-safe, bcrypt, crypt, 'BinHex', and
    IMAP-modified UTF-7 alphabets. Custom engines can be created to
    support unique base 64 encoding and decoding needs.</li>
      <li><strong>Downloads:</strong> 46121</li>
    </ul>
</details>
<details>
  <summary><a href='https://caugi.org/'><strong>caugi</strong></a>: Causal Graph Interface</summary>
    <ul>
      <li><strong>Author:</strong> Frederik Fabricius-Bjerre</li>
      <li><strong>URL:</strong> <a href='https://caugi.org/'>https://caugi.org/</a></li>
      <li><strong>Description:</strong> Create, query, and modify causal graphs. 'caugi' (Causal Graph
    Interface) is a causality-first, high performance graph package that
    provides a simple interface to build, structure, and examine causal
    relationships.</li>
      <li><strong>Downloads:</strong> 12391</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/mrchypark/churon'><strong>churon</strong></a>: 'ONNX Runtime' Integration</summary>
    <ul>
      <li><strong>Author:</strong> Chanyub Park</li>
      <li><strong>URL:</strong> <a href='https://github.com/mrchypark/churon'>https://github.com/mrchypark/churon</a></li>
      <li><strong>Description:</strong> Provides high-performance R bindings for 'ONNX Runtime'
    <https://onnxruntime.ai/>, enabling efficient machine learning model inference. Written in 'Rust' for memory safety
    and speed, the package supports cross-platform model execution with multiple
    execution providers. Includes comprehensive error handling and validation,
    with bundled MNIST example model for immediate testing and prototyping.
    Designed for production use with support for macOS (arm64), Linux (x64/arm64),
    and Windows (x64). Runtime libraries are downloaded on explicit request from
    <https://github.com/microsoft/onnxruntime/releases>.</li>
      <li><strong>Downloads:</strong> 1058</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/Yousa-Mirage/r-cidian'><strong>cidian</strong></a>: Read and Parse Chinese Input-Method Dictionaries</summary>
    <ul>
      <li><strong>Author:</strong> Hao Cheng</li>
      <li><strong>URL:</strong> <a href='https://github.com/Yousa-Mirage/r-cidian'>https://github.com/Yousa-Mirage/r-cidian</a></li>
      <li><strong>Description:</strong> Read Chinese input-method dictionary files into a common 'R' data
    model. The 'Rust' backend supports Sogou, QQ Pinyin, and Baidu dictionary
    formats and preserves source metadata, code components, and weights. This is
    useful for building a custom Chinese word segmentation dictionary.</li>
      <li><strong>Downloads:</strong> 1164</li>
    </ul>
</details>
<details>
  <summary><a href='https://cifly.dev/'><strong>ciflyr</strong></a>: Reachability-Based Primitives for Graphical Causal Inference</summary>
    <ul>
      <li><strong>Author:</strong> Marcel Wienöbst</li>
      <li><strong>URL:</strong> <a href='https://cifly.dev/'>https://cifly.dev/</a></li>
      <li><strong>Description:</strong> Provides a framework for specifying and running flexible
    linear-time reachability-based algorithms for graphical causal inference. Rule
    tables are used to encode and customize the reachability algorithm to typical
    causal and probabilistic reasoning tasks such as finding d-connected nodes or
    more advanced applications. For more information, see Wienöbst, Weichwald and
    Henckel (2025) <doi:10.48550/arXiv.2506.15758>.</li>
      <li><strong>Downloads:</strong> 3520</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/csiro/connectivity'><strong>connectivity</strong></a>: Multi-Resolution Landscape Connectivity</summary>
    <ul>
      <li><strong>Author:</strong> Roozbeh Valavi</li>
      <li><strong>URL:</strong> <a href='https://github.com/csiro/connectivity'>https://github.com/csiro/connectivity</a></li>
      <li><strong>Description:</strong> Implements an efficient multi-resolution least-cost algorithm for
    calculating connectivity-based biodiversity indicators, including Connected
    Habitat (connectivity-adjusted condition), the Protected Area Connectedness
    Index (PARC-connectedness), and the Bioclimatic Ecosystem Resilience Index
    (BERI). The algorithm maintains fine spatial resolution near each focal
    cell and progressively coarsens with distance, enabling large-scale
    connectivity calculations. The package accepts raster files and 'terra'
    SpatRaster objects, supports polygon analysis boundaries and tiled
    processing of large datasets, and calls the 'connectivity-core' numerical
    engine, written in 'Rust', through 'extendr'. The methodology is described
    in Valavi et al. (2026) <doi:10.32942/X2S68V>. Bundled example rasters for
    Tasmania are separately licensed under CC BY-NC-SA 4.0.</li>
      <li><strong>Downloads:</strong> 457</li>
    </ul>
</details>
<details>
  <summary><a href='https://docs.ropensci.org/datefixR/'><strong>datefixR</strong></a>: Standardize Dates in Different Formats or with Missing Data</summary>
    <ul>
      <li><strong>Author:</strong> Nathan Constantine-Cooke</li>
      <li><strong>URL:</strong> <a href='https://docs.ropensci.org/datefixR/'>https://docs.ropensci.org/datefixR/</a></li>
      <li><strong>Description:</strong> There are many different formats dates are commonly
    represented with: the order of day, month, or year can differ,
    different separators ("-", "/", or whitespace) can be used, months can
    be numerical, names, or abbreviations and year given as two digits or
    four. 'datefixR' takes dates in all these different formats and
    converts them to R's built-in date class. If 'datefixR' cannot
    standardize a date, such as because it is too malformed, then the user
    is told which date cannot be standardized and the corresponding ID for
    the row. 'datefixR' also allows the imputation of missing days and
    months with user-controlled behavior.</li>
      <li><strong>Downloads:</strong> 25326</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/ipea/enderecobr'><strong>enderecobr</strong></a>: Padronizador de Endereços Brasileiros (Brazilian Addresses
Standardizer)</summary>
    <ul>
      <li><strong>Author:</strong> Daniel Herszenhut</li>
      <li><strong>URL:</strong> <a href='https://github.com/ipea/enderecobr'>https://github.com/ipea/enderecobr</a></li>
      <li><strong>Description:</strong> Padroniza endereços brasileiros a partir de diferentes
    critérios. Os métodos de padronização incluem apenas manipulações
    básicas de strings, não oferecendo suporte a correspondências
    probabilísticas entre strings. (Standardizes brazilian addresses using
    different criteria. Standardization methods include only basic string
    manipulation, not supporting probabilistic matches between strings.)</li>
      <li><strong>Downloads:</strong> 75188</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/jolars/eulerr'><strong>eulerr</strong></a>: Area-Proportional Euler and Venn Diagrams</summary>
    <ul>
      <li><strong>Author:</strong> Johan Larsson</li>
      <li><strong>URL:</strong> <a href='https://github.com/jolars/eulerr'>https://github.com/jolars/eulerr</a></li>
      <li><strong>Description:</strong> Generate area-proportional Euler diagrams using numerical
    optimization. An Euler diagram is a generalization of a Venn diagram,
    relaxing the criterion that all interactions need to be represented.
    Diagrams may be fit with circles, ellipses, squares, and rectangles via a
    wide range of inputs and can be visualized in numerous ways. The fitting
    engine is described in Larsson and Lee (2026)
    <doi:10.48550/arXiv.2611.02198>.</li>
      <li><strong>Downloads:</strong> 250052</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/firstzeroenergy/fastgeojson'><strong>fastgeojson</strong></a>: High-Performance 'GeoJSON' and 'JSON' Serialization</summary>
    <ul>
      <li><strong>Author:</strong> Alex Jorion</li>
      <li><strong>URL:</strong> <a href='https://github.com/firstzeroenergy/fastgeojson'>https://github.com/firstzeroenergy/fastgeojson</a></li>
      <li><strong>Description:</strong> Converts R objects such as data frames, lists and vectors into
    'JSON' strings, and 'sf' spatial objects into 'GeoJSON'. The core encoders
    are implemented in 'Rust' using the 'extendr' framework and are designed
    to efficiently serialize large tabular and spatial datasets. Returns
    serialized 'JSON' text, allowing applications such as 'shiny' or web APIs
    to transfer data to client-side 'JavaScript' libraries without additional
    encoding overhead.</li>
      <li><strong>Downloads:</strong> 3610</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/shrektan/fcl'><strong>fcl</strong></a>: A Financial Calculator</summary>
    <ul>
      <li><strong>Author:</strong> Xianying Tan</li>
      <li><strong>URL:</strong> <a href='https://github.com/shrektan/fcl'>https://github.com/shrektan/fcl</a></li>
      <li><strong>Description:</strong> A financial calculator that provides very fast implementations
    of common financial indicators using 'Rust' code. It includes functions for
    bond-related indicators, such as yield to maturity ('YTM'), modified duration,
    and Macaulay duration, as well as functions for calculating time-weighted
    and money-weighted rates of return (using 'Modified Dietz' method) for multiple portfolios,
    given their market values and profit and loss ('PnL') data. 'fcl' is designed
    to be efficient and accurate for financial analysis and computation. The methods
    used in this package are based on the following references:
    <https://en.wikipedia.org/wiki/Modified_Dietz_method>,
    <https://en.wikipedia.org/wiki/Time-weighted_return>.</li>
      <li><strong>Downloads:</strong> 359475</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/ABindoff/fibr'><strong>fibr</strong></a>: Prior-Fraction Diagnostics for Hierarchical Models</summary>
    <ul>
      <li><strong>Author:</strong> Aidan D Bindoff</li>
      <li><strong>URL:</strong> <a href='https://github.com/ABindoff/fibr'>https://github.com/ABindoff/fibr</a></li>
      <li><strong>Description:</strong> Computes the prior fraction, the per-group pooling or shrinkage
    factor, for hierarchical models, including directly from 'brms' fits. For
    each group-level coefficient the prior fraction is the share of the
    posterior precision contributed by the shrinkage prior relative to the
    likelihood; values near one indicate a coefficient that is prior-dominated
    (the centring/non-centring funnel regime), values near zero indicate a
    likelihood-dominated coefficient that is well identified from the data.
    These quantities are invisible to standard convergence diagnostics such as
    R-hat and effective sample size, and they indicate where a non-centred
    reparameterisation is likely to help. A companion advisor reports the same
    decomposition for changepoint random effects fitted with 'smoothbp'. The
    underlying geometry (the Fisher-metric connection on the base-fiber split,
    for which this connection is flat so the obstruction is statistical rather
    than geometric) is described in Bindoff (2026)
    <doi:10.5281/zenodo.20724550>; code reproducing the paper is in the
    package's source repository.</li>
      <li><strong>Downloads:</strong> 1663</li>
    </ul>
</details>
<details>
  <summary><a href='https://castlaboratory.github.io/fieldopt/'><strong>fieldopt</strong></a>: Area-Frame and Dual-Frame Survey Design under Real Field Cost</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://castlaboratory.github.io/fieldopt/'>https://castlaboratory.github.io/fieldopt/</a></li>
      <li><strong>Description:</strong> Design of agricultural and other area-frame and dual-frame
    (area plus list) sample surveys that go to the field, with the real
    cost of field work (travel between sampling units plus interviews)
    next to the variance of the design-based estimator. Travel matrices
    from coordinates or a road network; GRASP routing of the field work
    for one or several teams, with call-backs to the units a visit could
    not complete; stratified spatially balanced (local
    pivotal) or spatially ordered systematic selection of segments with
    interpenetrating replicates; points inside segments with multiplicity
    (expected-hits) estimation; closed, open and weighted segment
    estimators; Horvitz-Thompson estimation with local-mean or replicate
    variances; cost-aware allocation across strata for one or several
    study variables, Hartley's dual-frame
    allocation with an overlap, and two-stage allocation with a cost
    function; and the cost-variance frontier of a design by simulation.
    The computational engine is the Rust crate 'fieldopt-core'. The
    methods follow Grafström, Lundström and Schelin (2012)
    <doi:10.1111/j.1541-0420.2011.01699.x> for the local pivotal method,
    Grafström and Schelin (2014) <doi:10.1111/sjos.12016> for the
    local-mean variance, Hartley (1962) for the dual-frame design, and
    Beardwood, Halton and Hammersley (1959)
    <doi:10.1017/S0305004100034095> for the square-root law of travel
    behind the cost curve.</li>
      <li><strong>Downloads:</strong> 1090</li>
    </ul>
</details>
<details>
  <summary><a href='https://albersonmiranda.github.io/fio/'><strong>fio</strong></a>: Friendly Input-Output Analysis</summary>
    <ul>
      <li><strong>Author:</strong> Alberson da Silva Miranda</li>
      <li><strong>URL:</strong> <a href='https://albersonmiranda.github.io/fio/'>https://albersonmiranda.github.io/fio/</a></li>
      <li><strong>Description:</strong> Simplifies the process of economic input-output analysis by combining
  user-friendly interfaces with high-performance computation. It provides tools
  for analyzing both single-region and multi-regional economic systems through a
  hybrid architecture that pairs R's accessibility with Rust's computational efficiency.</li>
      <li><strong>Downloads:</strong> 202567</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/StrategicProjects/foresightr'><strong>foresightr</strong></a>: Forecasts Chosen by What Would Have Worked</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://github.com/StrategicProjects/foresightr'>https://github.com/StrategicProjects/foresightr</a></li>
      <li><strong>Description:</strong> Time series forecasting that replays the past before trusting a
    model: a rolling-origin backtest, Tashman (2000)
    <doi:10.1016/S0169-2070(00)00065-0>, refits every candidate at each
    origin, the choice is made by out-of-sample error, and prediction
    intervals are quantiles of the errors actually observed, for each horizon
    and for totals of the next periods. Models include seasonal ARIMA by
    exact maximum likelihood with automatic orders, Hyndman and Khandakar
    (2008) <doi:10.18637/jss.v027.i03>; exponential smoothing in state space
    form, Hyndman, Koehler, Snyder and Grose (2002)
    <doi:10.1016/S0169-2070(01)00110-8>; the Theta method, Assimakopoulos
    and Nikolopoulos (2000) <doi:10.1016/S0169-2070(00)00066-2>; a trend with
    changepoints and events in the manner of Taylor and Letham (2018)
    <doi:10.1080/00031305.2017.1380080>; TBATS, De Livera, Hyndman and Snyder
    (2011) <doi:10.1198/jasa.2011.tm09771>; seasonal-trend decompositions by
    LOESS for one or several seasonal periods, Bandara, Hyndman and Bergmeir
    (2021) <doi:10.48550/arXiv.2107.13462>; the method of Croston (1972)
    <doi:10.1057/jors.1972.50> for intermittent demand; and ensembles. The
    computations are done by the 'Rust' crate 'foresight', bundled with the
    package.</li>
      <li><strong>Downloads:</strong> 941</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/fozzieverse/fozziejoin'><strong>fozziejoin</strong></a>: Utilities for Joining Dataframes with Inexact Matching</summary>
    <ul>
      <li><strong>Author:</strong> Jon Downs</li>
      <li><strong>URL:</strong> <a href='https://github.com/fozzieverse/fozziejoin'>https://github.com/fozzieverse/fozziejoin</a></li>
      <li><strong>Description:</strong> Provides functions for joining data frames based on inexact
    criteria, including string distance, Manhattan distance, Euclidean
    distance, and interval overlap. This API is designed as a modern,
    performance-oriented alternative to the 'fuzzyjoin' package (Robinson 2026)
    <doi:10.32614/CRAN.package.fuzzyjoin>. String distance functions utilizing
    'q-grams' are adapted with permission from the 'textdistance' 'Rust' crate
    (Orsinium 2024) <https://docs.rs/textdistance/latest/textdistance/>. Other
    string distance calculations rely on the 'rapidfuzz' 'Rust' crate (Bachmann
    2023) <https://docs.rs/rapidfuzz/0.5.0/rapidfuzz/>. Interval joins are
    backed by a Adelson-Velsky and Landis tree as implemented by the 'interavl'
    'Rust' crate <https://docs.rs/interavl/0.5.0/interavl/>.</li>
      <li><strong>Downloads:</strong> 2899</li>
    </ul>
</details>
<details>
  <summary><a href='https://walker-data.com/freestiler/'><strong>freestiler</strong></a>: Create Vector Tiles from Spatial Data</summary>
    <ul>
      <li><strong>Author:</strong> Kyle Walker</li>
      <li><strong>URL:</strong> <a href='https://walker-data.com/freestiler/'>https://walker-data.com/freestiler/</a></li>
      <li><strong>Description:</strong> Create vector tile archives in 'PMTiles' format from 'sf' spatial
    data frames. Supports 'Mapbox Vector Tile' ('MVT') and 'MapLibre Tile'
    ('MLT') output formats. Uses a 'Rust' backend via 'extendr' for fast,
    in-memory tiling with zero external system dependencies.</li>
      <li><strong>Downloads:</strong> 3969</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/CausalDisco/gadjid'><strong>gadjid</strong></a>: Graph Adjustment Identification Distances for Causal Graphs</summary>
    <ul>
      <li><strong>Author:</strong> Sebastian Weichwald</li>
      <li><strong>URL:</strong> <a href='https://github.com/CausalDisco/gadjid'>https://github.com/CausalDisco/gadjid</a></li>
      <li><strong>Description:</strong> Make efficient Rust implementations of graph adjustment
    identification distances available in R. These distances (based on ancestor,
    optimal, and parent adjustment) count how often the respective adjustment
    identification strategy leads to causal inferences that are incorrect
    relative to a ground-truth graph when applied to a candidate graph instead.
    See also Henckel, Würtzen, Weichwald (2024) <doi:10.48550/arXiv.2402.08616>.</li>
      <li><strong>Downloads:</strong> 2945</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/brownag/geodensity'><strong>geodensity</strong></a>: Geodesic Kernel Density Estimation for Spatial Data</summary>
    <ul>
      <li><strong>Author:</strong> Andrew Gene Brown</li>
      <li><strong>URL:</strong> <a href='https://github.com/brownag/geodensity'>https://github.com/brownag/geodensity</a></li>
      <li><strong>Description:</strong> Compute kernel density estimates on geographic data using geodesic distances.
Combines the terra package's efficient raster processing with a parallelized Rust backend
to deliver scalable, accurate density estimation for large geospatial datasets without.</li>
      <li><strong>Downloads:</strong> NA</li>
    </ul>
</details>
<details>
  <summary><a href='https://r.ggsql.org'><strong>ggsql</strong></a>: Grammar of Graphics for SQL</summary>
    <ul>
      <li><strong>Author:</strong> Thomas Lin Pedersen</li>
      <li><strong>URL:</strong> <a href='https://r.ggsql.org'>https://r.ggsql.org</a></li>
      <li><strong>Description:</strong> Allows you to write queries that combine SQL (Structured Query
  Language) data retrieval with visualization specifications in a single,
  composable syntax. The 'ggsql' package binds directly with the 'ggsql' 'Rust'
  library and allows you to set up readers and writers and execute queries
  against it. The package also offers 'knitr' and 'shiny' integration allowing
  the user to use 'ggsql' in both frameworks.</li>
      <li><strong>Downloads:</strong> 3565</li>
    </ul>
</details>
<details>
  <summary><a href='http://projects.indicatrix.org/gtfsrealtime-r/'><strong>gtfsrealtime</strong></a>: Read GTFS-Realtime Files into Data Frames</summary>
    <ul>
      <li><strong>Author:</strong> Matthew Bhagat-Conway</li>
      <li><strong>URL:</strong> <a href='http://projects.indicatrix.org/gtfsrealtime-r/'>http://projects.indicatrix.org/gtfsrealtime-r/</a></li>
      <li><strong>Description:</strong> GTFS-realtime is a format transit agencies use to provide current vehicle positions, predicted
    arrival times, and service alerts. This package provides efficient functions to read this format into
    data frames. It can be used to retrieve current data or to process archived data.</li>
      <li><strong>Downloads:</strong> 2325</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/extendr/h3o'><strong>h3o</strong></a>: H3 Geospatial Indexing System</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/extendr/h3o'>https://github.com/extendr/h3o</a></li>
      <li><strong>Description:</strong> A dependency free interface to the H3 geospatial indexing system utilizing the Rust library 'h3o' <https://github.com/HydroniumLabs/h3o> via the 'extendr' library <https://github.com/extendr/extendr>.</li>
      <li><strong>Downloads:</strong> 8551</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/DyfanJones/heck'><strong>heck</strong></a>: Highly Performant String Case Converter</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://github.com/DyfanJones/heck'>https://github.com/DyfanJones/heck</a></li>
      <li><strong>Description:</strong> Provides a case conversion between common cases like CamelCase and 
    snake_case. Using the 'rust crate heck' <https://github.com/withoutboats/heck>
    as the backend for a highly performant case conversion for 'R'.</li>
      <li><strong>Downloads:</strong> 12703</li>
    </ul>
</details>
<details>
  <summary><a href='https://christophertkenny.com/ipf/'><strong>ipf</strong></a>: Iterative Proportional Fitting</summary>
    <ul>
      <li><strong>Author:</strong> Christopher T. Kenny</li>
      <li><strong>URL:</strong> <a href='https://christophertkenny.com/ipf/'>https://christophertkenny.com/ipf/</a></li>
      <li><strong>Description:</strong> Fast raking for survey weighting. The computational core
    is written in Rust for speed. Supports multiple raking variables,
    automatic variable selection, weight bounding, and comprehensive
    diagnostics.</li>
      <li><strong>Downloads:</strong> 1431</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/AlexanderHenzi/isodistrreg'><strong>isodistrreg</strong></a>: Isotonic Distributional Regression (IDR)</summary>
    <ul>
      <li><strong>Author:</strong> Bram van den Heuvel</li>
      <li><strong>URL:</strong> <a href='https://github.com/AlexanderHenzi/isodistrreg'>https://github.com/AlexanderHenzi/isodistrreg</a></li>
      <li><strong>Description:</strong> Distributional regression under stochastic order restrictions for
    numeric and binary response variables and partially ordered covariates,
    including right-censored responses via Survival-IDR. See Henzi, Ziegel,
    Gneiting (2021) <doi:10.1111/rssb.12450> and Bladt, Henzi, van den Heuvel,
    Ziegel (2026) <doi:10.48550/arXiv.2608.02914>.</li>
      <li><strong>Downloads:</strong> 9912</li>
    </ul>
</details>
<details>
  <summary><a href='https://yousa-mirage.github.io/jiebaRS/'><strong>jiebaRS</strong></a>: Chinese Text Segmentation, POS Tagging, and Keyword Extraction</summary>
    <ul>
      <li><strong>Author:</strong> Hao Cheng</li>
      <li><strong>URL:</strong> <a href='https://yousa-mirage.github.io/jiebaRS/'>https://yousa-mirage.github.io/jiebaRS/</a></li>
      <li><strong>Description:</strong> Provides fast Chinese text segmentation, keyword extraction
    via 'TF-IDF' and 'TextRank', and part-of-speech tagging, powered by a
    'Rust' backend ('jieba-rs'). Supports custom dictionaries, user words,
    stop words, IDF files, and HMM models, with parallel batch processing
    of multiple strings. Serves as a modern, maintained replacement for
    the 'jiebaR' package.</li>
      <li><strong>Downloads:</strong> 5583</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/kollerma/jss-style-checker'><strong>jsslintr</strong></a>: JSS 'LaTeX'/'BibTeX' Style Checker</summary>
    <ul>
      <li><strong>Author:</strong> Manuel Koller</li>
      <li><strong>URL:</strong> <a href='https://github.com/kollerma/jss-style-checker'>https://github.com/kollerma/jss-style-checker</a></li>
      <li><strong>Description:</strong> Lints 'LaTeX'/'BibTeX' manuscripts against the Journal of Statistical
    Software (JSS) style guide. Wraps the same 'Rust' rule engine used by the
    standalone 'jsslint' binary, the browser/'WASM' build, and the 'Python'
    binding, exposed to R via 'extendr'.</li>
      <li><strong>Downloads:</strong> 1393</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/jimeharrisjr/rust-dmd'><strong>koopman.dmd</strong></a>: Koopman Operator and Dynamic Mode Decomposition for Dynamical
Systems</summary>
    <ul>
      <li><strong>Author:</strong> James Harris</li>
      <li><strong>URL:</strong> <a href='https://github.com/jimeharrisjr/rust-dmd'>https://github.com/jimeharrisjr/rust-dmd</a></li>
      <li><strong>Description:</strong> Dynamic Mode Decomposition (DMD) with Koopman operator theory
    extensions, powered by a Rust backend via 'extendr'. Provides standard DMD
    as described in Schmid (2010) <doi:10.1017/S0022112010001217>, DMD with
    control for forced linear systems following Proctor, Brunton, and Kutz
    (2016) <doi:10.1137/15M1013857>, Extended DMD with lifting functions,
    Hankel-DMD via time-delay embedding, Generalized Laplace Analysis for
    direct eigenfunction computation, and harmonic time averages and
    mesochronic harmonic plots for phase space analysis as developed in Mezic
    (2020) <doi:10.48550/arXiv.2009.05883>. Includes built-in area-preserving
    and chaotic maps for experimentation.</li>
      <li><strong>Downloads:</strong> 1049</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/JBGruber/libipldr'><strong>libipldr</strong></a>: R Bindings to 'Rust' 'IPLD' Libraries</summary>
    <ul>
      <li><strong>Author:</strong> Johannes B. Gruber</li>
      <li><strong>URL:</strong> <a href='https://github.com/JBGruber/libipldr'>https://github.com/JBGruber/libipldr</a></li>
      <li><strong>Description:</strong> Provides R bindings to decode DAG-CBOR (Directed Acyclic Graph
    Concise Binary Object Representation) encoded data, CIDs (Content Identifiers),
    and CAR (Content Addressable aRchive) files using the 'Rust' 'IPLD'
    (InterPlanetary Linked Data) crates 'ipld-core'
    <https://github.com/ipld/rust-ipld-core> and 'serde_ipld_dagcbor'
    <https://github.com/ipld/serde_ipld_dagcbor>.
    This is especially useful for working with data from 'IPFS'
    (InterPlanetary File System) and 'AtProto' (Bluesky) applications.</li>
      <li><strong>Downloads:</strong> 2179</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/DyfanJones/llmjson'><strong>llmjson</strong></a>: Repair Malformed JSON Strings</summary>
    <ul>
      <li><strong>Author:</strong> Dyfan Jones</li>
      <li><strong>URL:</strong> <a href='https://github.com/DyfanJones/llmjson'>https://github.com/DyfanJones/llmjson</a></li>
      <li><strong>Description:</strong> Repairs malformed JSON strings, particularly those generated by
    Large Language Models. Handles missing quotes, trailing commas, unquoted
    keys, and other common JSON syntax errors.</li>
      <li><strong>Downloads:</strong> 3451</li>
    </ul>
</details>
<details>
  <summary><a href='https://gregorlueg.github.io/manifoldsR/'><strong>manifoldsR</strong></a>: Fast Low-Dimensional Embeddings and Clustering via 'Rust'</summary>
    <ul>
      <li><strong>Author:</strong> Gregor Lueg</li>
      <li><strong>URL:</strong> <a href='https://gregorlueg.github.io/manifoldsR/'>https://gregorlueg.github.io/manifoldsR/</a></li>
      <li><strong>Description:</strong> 
    R interface to the Rust crates 'manifolds-rs', 'ann-search-rs' and
    'evoc-rs'. Builds 2D (or higher) embeddings with UMAP (McInnes et al.,
    2018) <doi:10.48550/arXiv.1802.03426>, t-SNE (van der Maaten and Hinton,
    2008) <https://jmlr.org/papers/v9/vandermaaten08a.html>, densMAP and
    den-SNE (Narayan et al., 2021) <doi:10.1038/s41587-020-00801-7>, PHATE
    (Moon et al., 2019) <doi:10.1038/s41587-019-0336-3>, PaCMAP (Wang et al.,
    2021) <https://jmlr.org/papers/v22/20-1061.html>, ForceAtlas2 (Jacomy et
    al., 2014) <doi:10.1371/journal.pone.0098679>, DREAMS and diffusion maps.
    Also generates approximate nearest neighbour graphs that every method can
    reuse, plus EVoC and k-means clustering. Multi-threaded via 'Rayon', with
    f32 or f64 precision.</li>
      <li><strong>Downloads:</strong> 572</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/ixpantia/orbweaver-r'><strong>orbweaver</strong></a>: Fast and Efficient Graph Data Structures</summary>
    <ul>
      <li><strong>Author:</strong> ixpantia, SRL</li>
      <li><strong>URL:</strong> <a href='https://github.com/ixpantia/orbweaver-r'>https://github.com/ixpantia/orbweaver-r</a></li>
      <li><strong>Description:</strong> Seamlessly build and manipulate graph structures, leveraging
    its high-performance methods for filtering, joining, and mutating
    data. Ensures that mutations and changes to the graph are performed in
    place, streamlining your workflow for optimal productivity.</li>
      <li><strong>Downloads:</strong> 11073</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/StrategicProjects/osmnxr'><strong>osmnxr</strong></a>: An R Port of 'OSMnx' for 'OpenStreetMap' Street Networks</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://github.com/StrategicProjects/osmnxr'>https://github.com/StrategicProjects/osmnxr</a></li>
      <li><strong>Description:</strong> An R port of 'OSMnx', the 'Python' library by Geoff Boeing
    (Boeing, 2025, <doi:10.1111/gean.70009>), to download, model, simplify,
    analyze and visualize street networks and other geospatial features from
    'OpenStreetMap'. The public interface, the modelling choices and the
    'Overpass' queries are those of 'OSMnx', translated to a
    'tidyverse'-friendly R interface; the port was written with the assistance
    of AI coding tools and is not affiliated with the 'OSMnx' project. Build
    routable graphs
    from a place name, address, point or bounding box; simplify topology;
    compute shortest paths, isochrones and urban metrics (intersection density,
    circuity, street-orientation entropy, centrality); and export to 'sf',
    'sfnetworks' and 'MapLibre'. Heavy graph computation is performed by the
    bundled 'Rust' crate 'osmnxr-core'.</li>
      <li><strong>Downloads:</strong> 1912</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/StrategicProjects/pdfsigner'><strong>pdfsigner</strong></a>: Digitally Sign and Verify PDF Documents</summary>
    <ul>
      <li><strong>Author:</strong> Andre Leite</li>
      <li><strong>URL:</strong> <a href='https://github.com/StrategicProjects/pdfsigner'>https://github.com/StrategicProjects/pdfsigner</a></li>
      <li><strong>Description:</strong> Digitally sign PDF documents with a 'PKCS#12' keystore and verify
    their signatures. Signing produces a detached 'PKCS#7' / 'CMS' signature
    ('adbe.pkcs7.detached') over the document and is applied as an incremental
    update, so existing signatures remain valid. The cryptography and PDF
    manipulation are performed by a bundled, pure-'Rust' backend (the
    'pdf_signer' crate); no Java runtime, 'OpenSSL', or external command-line
    tools are required. Visible signature appearances with custom text are
    supported.</li>
      <li><strong>Downloads:</strong> 1357</li>
    </ul>
</details>
<details>
  <summary><a href='https://lapkb.github.io/Pmetrics/'><strong>Pmetrics</strong></a>: Pmetrics for Population Modeling and Simulation</summary>
    <ul>
      <li><strong>Author:</strong> Michael Neely</li>
      <li><strong>URL:</strong> <a href='https://lapkb.github.io/Pmetrics/'>https://lapkb.github.io/Pmetrics/</a></li>
      <li><strong>Description:</strong> Pmetrics is short for pharmacometrics, the discipline of
modeling drug kinetics and effects on biologic systems, including
disease progression. Models can be used to simulate novel therapeutic
dosing regimens and/or populations, informing trial design and dosing
strategies. The package supports primarily non-parametric but aims to support
parametric pharmacometric modeling and simulation with functions to
run and analyze the output from all three components of the Pmetrics
software suite for population pharmacometric data analysis.</li>
      <li><strong>Downloads:</strong> NA</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/StrategicProjects/polyglot-sql-r'><strong>polyglotSQL</strong></a>: SQL Parsing, Analysis and Dialect Translation</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://github.com/StrategicProjects/polyglot-sql-r'>https://github.com/StrategicProjects/polyglot-sql-r</a></li>
      <li><strong>Description:</strong> Parse, tokenize, validate, format, analyze and translate SQL
    between more than 30 dialects ('PostgreSQL', 'MySQL', 'BigQuery',
    'Snowflake', 'DuckDB', 'T-SQL', and others) using the 'polyglot-sql'
    Rust crate <https://github.com/tobilg/polyglot>, a Rust port of the
    'SQLGlot' 'Python' library.  All processing happens locally in the R
    session; no database connection, 'Python' runtime or external service
    is required.  Includes column-level lineage, structural query
    analysis, query optimization, 'AST' diffing and 'OpenLineage' facet
    generation.</li>
      <li><strong>Downloads:</strong> 1622</li>
    </ul>
</details>
<details>
  <summary><a href='https://davzim.github.io/rbm25/'><strong>rbm25</strong></a>: A Light Wrapper Around the 'BM25' 'Rust' Crate for Okapi BM25
Text Search</summary>
    <ul>
      <li><strong>Author:</strong> David Zimmermann-Kollenda</li>
      <li><strong>URL:</strong> <a href='https://davzim.github.io/rbm25/'>https://davzim.github.io/rbm25/</a></li>
      <li><strong>Description:</strong> 
    BM25 is a ranking function used by search engines to rank matching documents according to their relevance to a user's search query.
    This package provides a light wrapper around the 'BM25' 'rust' crate for Okapi BM25 text search.
    For more information, see Robertson et al. (1994) <https://trec.nist.gov/pubs/trec3/t3_proceedings.html>.</li>
      <li><strong>Downloads:</strong> 4652</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/Vadale/R-ebirth'><strong>relm</strong></a>: Local Large Language Models as Base-R Objects</summary>
    <ul>
      <li><strong>Author:</strong> Alessandro Vadala</li>
      <li><strong>URL:</strong> <a href='https://github.com/Vadale/R-ebirth'>https://github.com/Vadale/R-ebirth</a></li>
      <li><strong>Description:</strong> Load and run local large language models (through a vendored,
    patched 'llama.cpp') from R and work with them as plain data frames and
    matrices in base-R idiom. Provides model loading and tokenization (llm(),
    llm_tokens()), text generation (llm_generate()), next-token distributions
    (llm_logits()), embeddings (llm_embed()), and mechanistic
    interpretability tools -- activation tracing (llm_trace()), activation
    steering (llm_steer()), neuron ablation (llm_ablate()), and grouped statistical
    probes (llm_probe()). Vision-language
    models loaded with their projector take image input in generation and
    embeddings. A checksum-verified downloader (llm_download()) fetches pinned
    models.</li>
      <li><strong>Downloads:</strong> 1240</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/cboettig/roxigraph'><strong>roxigraph</strong></a>: 'RDF' and 'SPARQL' for R using 'Oxigraph'</summary>
    <ul>
      <li><strong>Author:</strong> Carl Boettiger</li>
      <li><strong>URL:</strong> <a href='https://github.com/cboettig/roxigraph'>https://github.com/cboettig/roxigraph</a></li>
      <li><strong>Description:</strong> Provides 'RDF' storage and 'SPARQL' 1.1 query capabilities by wrapping
    the 'Oxigraph' graph database library <https://github.com/oxigraph/oxigraph>. 
    Supports in-memory and persistent ('RocksDB') storage, multiple 'RDF' 
    serialization formats ('Turtle', 'N-Triples', 'RDF-XML', 'N-Quads', 'TriG'), 
    and full 'SPARQL' 1.1 Query and Update support. Built using the 'extendr' 
    framework for 'Rust'-R bindings.</li>
      <li><strong>Downloads:</strong> 2676</li>
    </ul>
</details>
<details>
  <summary><strong>RPesto</strong>: Phylogenetic Estimation of Shifts in the Tempo of Origination</summary>
    <ul>
      <li><strong>Author:</strong> Bjørn Tore Kopperud</li>
      <li><strong>URL:</strong> </li>
      <li><strong>Description:</strong> Implements diversification analyses using the phylogenetic birth-death-shift model. It leverages belief propagation techniques to calculate branch-specific diversification rates, see Kopperud & Hoehna (2025) <doi:10.1093/sysbio/syaf041>.</li>
      <li><strong>Downloads:</strong> 2941</li>
    </ul>
</details>
<details>
  <summary><a href='https://milkway.github.io/rpic-r/'><strong>rpic</strong></a>: The 'pic' Graphics Language Rendered to SVG, PNG and PDF</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://milkway.github.io/rpic-r/'>https://milkway.github.io/rpic-r/</a></li>
      <li><strong>Description:</strong> Renders diagrams written in the 'pic' picture-drawing language
    (Kernighan, 1984) to SVG, PNG and PDF, using 'rpic'
    <https://github.com/milkway/rpic-lang>, a reimplementation of 'pic' in
    'Rust' with no system dependencies. Includes a native circuit-element
    library in the spirit of 'circuit_macros', TeX math labels typeset
    natively, structured compile diagnostics, and a 'knitr' language engine
    for inline diagrams in 'R Markdown' and 'Quarto' documents.</li>
      <li><strong>Downloads:</strong> 1502</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/TodoEconometria/R-QUASAR'><strong>rquasar</strong></a>: Survey Microdata to Publication Tables with a 'Rust' Backend</summary>
    <ul>
      <li><strong>Author:</strong> Juan Marcelo Gutierrez Miranda</li>
      <li><strong>URL:</strong> <a href='https://github.com/TodoEconometria/R-QUASAR'>https://github.com/TodoEconometria/R-QUASAR</a></li>
      <li><strong>Description:</strong> Reads survey microdata in the formats used by statistical
    offices ('SPSS', 'Stata', 'SAS', fixed-width files with record layouts,
    'Excel', 'dBase', 'Parquet'), recodes survey missing values, builds
    codebooks and produces weighted tabulations with design-based standard
    errors (via 'survey', Lumley (2004) <doi:10.18637/jss.v009.i08>),
    regression tables and plots from a single registered context. Poverty
    measures of the Foster, Greer and Thorbecke (1984)
    <doi:10.2307/1913475> family and inequality indices (Gini, Theil,
    Atkinson) are estimated with linearization or replicate-weight standard
    errors (Langel and Tille (2013) <doi:10.1111/j.1467-985X.2012.01048.x>),
    by domain. Large delimited files are filtered, grouped and converted to
    'Parquet' in bounded memory by a 'Rust' backend built on 'Polars'.</li>
      <li><strong>Downloads:</strong> 100</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/alexhroom/rshift'><strong>rshift</strong></a>: Paleoecology Functions for Regime Shift Analysis</summary>
    <ul>
      <li><strong>Author:</strong> Alex H. Room</li>
      <li><strong>URL:</strong> <a href='https://github.com/alexhroom/rshift'>https://github.com/alexhroom/rshift</a></li>
      <li><strong>Description:</strong> Contains a variety of functions, based around
    regime shift analysis of paleoecological data.
    Citations:
    Rodionov() from Rodionov (2004) <doi:10.1029/2004GL019448>
    Lanzante() from Lanzante (1996) <doi:10.1002/(SICI)1097-0088(199611)16:11%3C1197::AID-JOC89%3E3.0.CO;2-L>
    Hellinger_trans from Numerical Ecology, Legendre & Legendre (ISBN 9780444538680)
    rolling_autoc from Liu, Gao & Wang (2018) <doi:10.1016/j.scitotenv.2018.06.276>
    Sample data sets lake_data & lake_RSI processed from Bush, Silman & Urrego (2004) <doi:10.1126/science.1090795>
    Sample data set January_PDO from NOAA: <https://www.ncei.noaa.gov/access/monitoring/pdo/>.</li>
      <li><strong>Downloads:</strong> 212231</li>
    </ul>
</details>
<details>
  <summary><a href='https://davzim.github.io/rtiktoken/'><strong>rtiktoken</strong></a>: A Byte-Pair-Encoding (BPE) Tokenizer for OpenAI's Large Language
Models</summary>
    <ul>
      <li><strong>Author:</strong> David Zimmermann-Kollenda</li>
      <li><strong>URL:</strong> <a href='https://davzim.github.io/rtiktoken/'>https://davzim.github.io/rtiktoken/</a></li>
      <li><strong>Description:</strong> A thin wrapper around the tiktoken-rs crate, allowing to encode text into Byte-Pair-Encoding (BPE) tokens and decode tokens back to text. This is useful to understand how Large Language Models (LLMs) perceive text. </li>
      <li><strong>Downloads:</strong> 7149</li>
    </ul>
</details>
<details>
  <summary><a href='https://milkway.github.io/rxeval/r/'><strong>rxeval</strong></a>: Evaluate 'ODK'/'OpenRosa' 'XForms' Logic</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://milkway.github.io/rxeval/r/'>https://milkway.github.io/rxeval/r/</a></li>
      <li><strong>Description:</strong> Check what a questionnaire's own rules say about a submission,
    and which of its expressions will behave differently on a tablet than
    in a browser. Wraps the 'rxeval' 'Rust' crate.</li>
      <li><strong>Downloads:</strong> 451</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/Prabashoka/scanr'><strong>scanr</strong></a>: Sequential Change-Point Detection via Nonparametric Inference</summary>
    <ul>
      <li><strong>Author:</strong> Ashoka Prabashwara</li>
      <li><strong>URL:</strong> <a href='https://github.com/Prabashoka/scanr'>https://github.com/Prabashoka/scanr</a></li>
      <li><strong>Description:</strong> Detects change points in long univariate time series using the SCAN
    framework. The implementation uses a native Rust backend exposed to R via 'extendr'.</li>
      <li><strong>Downloads:</strong> 1188</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/atsyplenkov/sceua/'><strong>sceua</strong></a>: Shuffled Complex Evolution Algorithm for Optimization</summary>
    <ul>
      <li><strong>Author:</strong> Anatoly Tsyplenkov</li>
      <li><strong>URL:</strong> <a href='https://github.com/atsyplenkov/sceua/'>https://github.com/atsyplenkov/sceua/</a></li>
      <li><strong>Description:</strong> Provides an 'R' interface to a 'Rust' implementation of the
    Shuffled Complex Evolution - University of Arizona (SCE-UA) global
    optimization algorithm (Duan et al., 1992). SCE-UA combines simplex search, competitive
    evolution, and complex shuffling to solve nonlinear, non-convex,
    continuous parameter estimation problems. The method is commonly used
    for calibrating hydrological and environmental models and follows the
    algorithm proposed by Duan et al. (1992) <doi:10.1029/91WR02985>.</li>
      <li><strong>Downloads:</strong> 1650</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/ABindoff/smoothbp'><strong>smoothbp</strong></a>: Hierarchical Piecewise Regression with Smoothed Change-Points</summary>
    <ul>
      <li><strong>Author:</strong> Aidan D Bindoff</li>
      <li><strong>URL:</strong> <a href='https://github.com/ABindoff/smoothbp'>https://github.com/ABindoff/smoothbp</a></li>
      <li><strong>Description:</strong> Fits Bayesian hierarchical piecewise regression models with 
    multiple logistic-smoothed change-points. Non-linear parameters (change-point 
    locations and transition sharpness) and linear parameters can each be 
    conditioned on covariates and factors via flexible design matrices. 
    A random-intercept structure is supported for any parameter. Spike-and-slab 
    regularization is supported for selecting the number of breakpoints. 
    Posterior inference uses a Metropolis-within-Gibbs sampler implemented 
    in 'Rust' for speed. Methods are based on the smooth transition 
    piecewise regression model of Bacon and Watts (1971) <doi:10.2307/2334389>
    and variable selection spike-and-slab priors of Kuo and Mallick (1998)
    <https://www.jstor.org/stable/25053023>. Methods are described in
    Bindoff (2026) <doi:10.48550/arXiv.2606.19044>.</li>
      <li><strong>Downloads:</strong> 2160</li>
    </ul>
</details>
<details>
  <summary><a href='https://ryanzomorrodi.github.io/socratadata/'><strong>socratadata</strong></a>: Explore Socrata Data with Ease</summary>
    <ul>
      <li><strong>Author:</strong> Ryan Zomorrodi</li>
      <li><strong>URL:</strong> <a href='https://ryanzomorrodi.github.io/socratadata/'>https://ryanzomorrodi.github.io/socratadata/</a></li>
      <li><strong>Description:</strong> Provides an interface to search, read, query, and retrieve metadata for 
    datasets hosted on 'Socrata' open data portals. Supports all 'Socrata' data types, 
    including spatial data returned as 'sf' objects. </li>
      <li><strong>Downloads:</strong> 4042</li>
    </ul>
</details>
<details>
  <summary><a href='https://milkway.github.io/dune/r/'><strong>spice</strong></a>: Circuit Simulation with a 'SPICE3f5'-Derived Engine</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://milkway.github.io/dune/r/'>https://milkway.github.io/dune/r/</a></li>
      <li><strong>Description:</strong> Runs 'SPICE3' circuit netlists (operating point, DC sweep,
    transient, small-signal AC, pole-zero, noise, distortion, transfer
    function and sensitivity analyses) on 'Dune', a circuit simulator
    written in 'Rust' and derived from Berkeley 'SPICE3f5', validated
    against 'ngspice'. Results come back as long tibbles ready for
    plotting, and plots can be read from and written to 'SPICE3'
    rawfiles for exchange with other simulators.</li>
      <li><strong>Downloads:</strong> 247</li>
    </ul>
</details>
<details>
  <summary><a href='https://walker-data.com/spopt-r/'><strong>spopt</strong></a>: Spatial Optimization for Regionalization, Facility Location, and
Market Analysis</summary>
    <ul>
      <li><strong>Author:</strong> Kyle Walker</li>
      <li><strong>URL:</strong> <a href='https://walker-data.com/spopt-r/'>https://walker-data.com/spopt-r/</a></li>
      <li><strong>Description:</strong> Implements spatial optimization algorithms across several
    problem families including contiguity-constrained regionalization, discrete
    facility location, market share analysis, and least-cost corridor and
    route optimization over raster cost surfaces. Facility location
    problems also accept user-supplied network travel-time matrices. Uses
    a 'Rust' backend via 'extendr' for graph and routing algorithms, and
    the 'HiGHS' solver via the 'highs' package for facility location
    mixed-integer programs. Method-level references are provided in the
    documentation of the individual functions.</li>
      <li><strong>Downloads:</strong> 3450</li>
    </ul>
</details>
<details>
  <summary><a href='https://dataupsurge.github.io/SQLFormatteR/'><strong>SQLFormatteR</strong></a>: Format SQL Queries</summary>
    <ul>
      <li><strong>Author:</strong> Morgan Durand</li>
      <li><strong>URL:</strong> <a href='https://dataupsurge.github.io/SQLFormatteR/'>https://dataupsurge.github.io/SQLFormatteR/</a></li>
      <li><strong>Description:</strong> A convenient interface for formatting 'SQL' queries directly
    within 'R'. It acts as a wrapper around the 'sql_format' Rust crate.
    The package allows you to format 'SQL' code with customizable options,
    including indentation, case formatting, and more, ensuring your 'SQL'
    queries are clean, readable, and consistent.</li>
      <li><strong>Downloads:</strong> 5085</li>
    </ul>
</details>
<details>
  <summary><a href='https://strategicprojects.github.io/tantivyr/'><strong>tantivyr</strong></a>: Fast Full-Text Search for R with 'Tantivy'</summary>
    <ul>
      <li><strong>Author:</strong> André Leite</li>
      <li><strong>URL:</strong> <a href='https://strategicprojects.github.io/tantivyr/'>https://strategicprojects.github.io/tantivyr/</a></li>
      <li><strong>Description:</strong> Index data frames and document collections and run fast full-text
    search entirely on your machine. 'tantivyr' wraps the 'Tantivy' 'Rust' search
    engine (a 'Lucene'-inspired library) to provide 'BM25' ranking, structured
    filters, snippet highlighting and incremental updates over an on-disk or
    in-memory index. First-class support is provided for stemming and stop words
    in Portuguese and English, making it well suited to public documents, news
    clippings, extracted 'PDF' text, transcripts and legal acts.</li>
      <li><strong>Downloads:</strong> 1820</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/Pierre9344/tarpolyglot'><strong>tarpolyglot</strong></a>: Run 'Python', 'Julia', 'Rust', and 'C++' Inside 'targets'
Pipeline Steps</summary>
    <ul>
      <li><strong>Author:</strong> Pierre Solomon</li>
      <li><strong>URL:</strong> <a href='https://github.com/Pierre9344/tarpolyglot'>https://github.com/Pierre9344/tarpolyglot</a></li>
      <li><strong>Description:</strong> Adds target constructors that make it easy to use 'Python', 'Julia',
    'Rust', and 'C++' inside a 'targets' pipeline using 'reticulate', 'JuliaCall',
    'rextendr', and 'Rcpp'. Provides tar_target_py(), tar_target_jl(),
    tar_target_rs(), and tar_target_cpp() (with matching _raw() variants), each
    mirroring 'targets' tar_target() and tar_target_raw() functions. 'Python'
    and 'Julia' steps run a script via a live interpreter with optional R pre-
    and post-scripts; 'Rust' and 'C++' steps compile functions and call them 
    from an R post-script. Results are then returned either as converted R
    objects or as files written to disk (format = "file"). Dynamic branching,
    environment/version selection, a 'crew' controller for isolation, and the
    full set of tar_target_raw() arguments are supported.</li>
      <li><strong>Downloads:</strong> 1313</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/kbvernon/tera-r'><strong>tera</strong></a>: Generate Text and Documents with the Tera Templating Engine</summary>
    <ul>
      <li><strong>Author:</strong> Kenneth Blake Vernon</li>
      <li><strong>URL:</strong> <a href='https://github.com/kbvernon/tera-r'>https://github.com/kbvernon/tera-r</a></li>
      <li><strong>Description:</strong> The 'tera' package uses 'extendr' to provide access to Vincent 
    Prouillet's 'Tera' templating engine in Rust. Users mainly interact with a 
    Tera R6 object, which serves as a template library with encapsulated methods 
    for rendering templates with a given context. Template syntax supports 
    additional logic, including built-in filters, tests, and functions, as well 
    as loops, conditions, and inheritance. Documentation for Tera's templating 
    syntax can be found at <https://keats.github.io/tera/>.</li>
      <li><strong>Downloads:</strong> 1109</li>
    </ul>
</details>
<details>
  <summary><a href='https://rtergo.pagacz.io'><strong>tergo</strong></a>: Style Your Code Fast</summary>
    <ul>
      <li><strong>Author:</strong> Konrad Pagacz</li>
      <li><strong>URL:</strong> <a href='https://rtergo.pagacz.io'>https://rtergo.pagacz.io</a></li>
      <li><strong>Description:</strong> Provides a set of functions
    that allow users for styling their R code according to
    the 'tidyverse' style guide. The package uses a native
    Rust implementation to ensure the highest performance.
    Learn more about 'tergo' at <https://rtergo.pagacz.io>.</li>
      <li><strong>Downloads:</strong> 4913</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/yihui/tinyimg'><strong>tinyimg</strong></a>: Optimize and Compress Images</summary>
    <ul>
      <li><strong>Author:</strong> Yihui Xie</li>
      <li><strong>URL:</strong> <a href='https://github.com/yihui/tinyimg'>https://github.com/yihui/tinyimg</a></li>
      <li><strong>Description:</strong> Optimize and compress images using 'Rust' libraries to reduce
    file sizes while maintaining image quality. Supports PNG palette
    reduction and dithering via the 'exoquant' crate before lossless PNG
    optimization via the 'oxipng' crate, and JPEG re-encoding via the
    'mozjpeg' crate. The package provides functions to optimize individual
    image files or entire directories, with configurable compression levels.
    Use tinyimg() as a convenient entry point for mixed PNG/JPEG workflows.</li>
      <li><strong>Downloads:</strong> 10671</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/mlverse/tok'><strong>tok</strong></a>: Fast Text Tokenization</summary>
    <ul>
      <li><strong>Author:</strong> Tomasz Kalinowski</li>
      <li><strong>URL:</strong> <a href='https://github.com/mlverse/tok'>https://github.com/mlverse/tok</a></li>
      <li><strong>Description:</strong> 
  Interfaces with the 'Hugging Face' tokenizers library to provide implementations
  of today's most used tokenizers such as the 'Byte-Pair Encoding' algorithm 
  <https://huggingface.co/docs/tokenizers/index>. It's extremely fast for both 
  training new vocabularies and tokenizing texts.</li>
      <li><strong>Downloads:</strong> 160330</li>
    </ul>
</details>
<details>
  <summary><a href='https://extendr.github.io/tomledit/'><strong>tomledit</strong></a>: Parse, Read, and Edit 'TOML'</summary>
    <ul>
      <li><strong>Author:</strong> Josiah Parry</li>
      <li><strong>URL:</strong> <a href='https://extendr.github.io/tomledit/'>https://extendr.github.io/tomledit/</a></li>
      <li><strong>Description:</strong> A toolkit for working with 'TOML' files in R while preserving
    formatting, comments, and structure. 'tomledit' enables serialization of R
    objects such as lists, data.frames, numeric, logical, and date vectors.</li>
      <li><strong>Downloads:</strong> 20660</li>
    </ul>
</details>
<details>
  <summary><a href='https://y-sunflower.github.io/tynding/'><strong>tynding</strong></a>: 'Typst' Bindings</summary>
    <ul>
      <li><strong>Author:</strong> Joseph Barbier</li>
      <li><strong>URL:</strong> <a href='https://y-sunflower.github.io/tynding/'>https://y-sunflower.github.io/tynding/</a></li>
      <li><strong>Description:</strong> Provides bindings to the 'Typst' typesetting system, enabling users to compile 'Typst' documents directly from R. The package interfaces with the 'Typst' 'Rust' library to render documents, making it possible to integrate 'Typst'-based workflows into R scripts, reports, and reproducible research pipelines.</li>
      <li><strong>Downloads:</strong> 209</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/lhdjung/unsum'><strong>unsum</strong></a>: Reconstruct Raw Data from Summary Statistics</summary>
    <ul>
      <li><strong>Author:</strong> Lukas Jung</li>
      <li><strong>URL:</strong> <a href='https://github.com/lhdjung/unsum'>https://github.com/lhdjung/unsum</a></li>
      <li><strong>Description:</strong> Reconstructs all possible raw data that could have led to reported
    summary statistics. Provides a wrapper for the 'Rust' implementation of the
    'CLOSURE' algorithm.</li>
      <li><strong>Downloads:</strong> 3816</li>
    </ul>
</details>
<details>
  <summary><a href='https://paulesantos.github.io/walkability/'><strong>walkability</strong></a>: Urban Walkability and Active Transit Network Analysis</summary>
    <ul>
      <li><strong>Author:</strong> Paul E. Santos Andrade</li>
      <li><strong>URL:</strong> <a href='https://paulesantos.github.io/walkability/'>https://paulesantos.github.io/walkability/</a></li>
      <li><strong>Description:</strong> High-performance geospatial graph analysis for urban street networks,
    walkability, and active mobility. Features topological diagnostics and
    controlled repair for user-provided networks, street-network acquisition from
    'OpenStreetMap', multi-threaded Rust kernels for isochrone-based reachable-network
    length metrics with partial-edge credits, and publication-ready 'ggplot2'
    visualizations. The accessibility measures draw on Hansen (1959)
    <doi:10.1080/01944365908978307>; street-network analysis follows
    Boeing (2017) <doi:10.1016/j.compenvurbsys.2017.05.004>; and
    betweenness centrality follows Freeman (1977) <doi:10.2307/3033543>.</li>
      <li><strong>Downloads:</strong> 729</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/thomasp85/waysign'><strong>waysign</strong></a>: Multi-Purpose and High-Performance Routing</summary>
    <ul>
      <li><strong>Author:</strong> Thomas Lin Pedersen</li>
      <li><strong>URL:</strong> <a href='https://github.com/thomasp85/waysign'>https://github.com/thomasp85/waysign</a></li>
      <li><strong>Description:</strong> Provides routing based on the 'path-tree' 'Rust' crate. The routing
    is general purpose in the sense that any type of R object can be associated
    with a path, not just a handler function.</li>
      <li><strong>Downloads:</strong> 9514</li>
    </ul>
</details>
<details>
  <summary><a href='https://github.com/bzhanglab/WebGestaltR'><strong>WebGestaltR</strong></a>: Gene Set Analysis Toolkit WebGestaltR</summary>
    <ul>
      <li><strong>Author:</strong> John Elizarraras</li>
      <li><strong>URL:</strong> <a href='https://github.com/bzhanglab/WebGestaltR'>https://github.com/bzhanglab/WebGestaltR</a></li>
      <li><strong>Description:</strong> The web version WebGestalt <https://www.webgestalt.org> supports 12 organisms, 354 gene identifiers and 321,251 function categories. Users can upload the data and functional categories with their own gene identifiers. In addition to the Over-Representation Analysis, WebGestalt also supports Gene Set Enrichment Analysis and Network Topology Analysis. The user-friendly output report allows interactive and efficient exploration of enrichment results. The WebGestaltR package not only supports all above functions but also can be integrated into other pipeline or simultaneously analyze multiple gene lists.</li>
      <li><strong>Downloads:</strong> 34345</li>
    </ul>
</details>
<details>
  <summary><a href='https://sachsmc.github.io/xactonomial/'><strong>xactonomial</strong></a>: Inference for Functions of Multinomial Parameters</summary>
    <ul>
      <li><strong>Author:</strong> Michael C Sachs</li>
      <li><strong>URL:</strong> <a href='https://sachsmc.github.io/xactonomial/'>https://sachsmc.github.io/xactonomial/</a></li>
      <li><strong>Description:</strong> We consider the problem where we observe k vectors (possibly of different lengths), each representing an independent multinomial random vector. For a given function that takes in the concatenated vector of multinomial probabilities and outputs a real number, this is a Monte Carlo estimation procedure of an exact p-value and confidence interval. The resulting inference is valid even in small samples, when the parameter is on the boundary, and when the function is not differentiable at the parameter value, all situations where asymptotic methods and the bootstrap would fail. For more details see Sachs, Fay, and Gabriel (2025) <doi:10.48550/arXiv.2406.19141>.</li>
      <li><strong>Downloads:</strong> 3734</li>
    </ul>
</details>
<details>
  <summary><a href='https://shrektan.github.io/ymd/'><strong>ymd</strong></a>: Parse 'YMD' Format Number or String to Date</summary>
    <ul>
      <li><strong>Author:</strong> Xianying Tan</li>
      <li><strong>URL:</strong> <a href='https://shrektan.github.io/ymd/'>https://shrektan.github.io/ymd/</a></li>
      <li><strong>Description:</strong> Convert 'YMD' format number or string to Date efficiently, using Rust's
    standard library. It also provides helper functions to handle Date, e.g., quick
    finding the beginning or end of the given period, adding months to Date, etc.</li>
      <li><strong>Downloads:</strong> 12387</li>
    </ul>
</details>
<details>
  <summary><a href='https://nanx.me/zmij/'><strong>zmij</strong></a>: Round-Trip-Safe Double-Precision Formatting</summary>
    <ul>
      <li><strong>Author:</strong> Nan Xiao</li>
      <li><strong>URL:</strong> <a href='https://nanx.me/zmij/'>https://nanx.me/zmij/</a></li>
      <li><strong>Description:</strong> Converts double-precision floating-point values to decimal strings
    with the shortest significands needed for round-trip recovery. Uses the
    'zmij' algorithm through a vendored 'Rust' implementation. The method is
    described in Zverovich (2025), "Faster Double-to-String Conversion"
    <https://vitaut.net/posts/2025/faster-dtoa/>. Provides vectorized
    formatting, a correctly rounded inverse parser, and explicit handling of
    missing and non-finite values.</li>
      <li><strong>Downloads:</strong> 1129</li>
    </ul>
</details>
<details>
  <summary><a href='https://archive.beniamino.org/zoomerjoin/'><strong>zoomerjoin</strong></a>: Superlatively Fast Fuzzy Joins</summary>
    <ul>
      <li><strong>Author:</strong> Beniamino Green</li>
      <li><strong>URL:</strong> <a href='https://archive.beniamino.org/zoomerjoin/'>https://archive.beniamino.org/zoomerjoin/</a></li>
      <li><strong>Description:</strong> Empowers users to fuzzily-merge data frames with millions or tens of millions of rows in minutes with low memory usage.  The package uses the locality sensitive hashing algorithms developed by Datar, Immorlica, Indyk and Mirrokni (2004) <doi:10.1145/997817.997857>, and Broder (1998) <doi:10.1109/SEQUEN.1997.666900> to avoid having to compare every pair of records in each dataset, resulting in fuzzy-merges that finish in linear time.</li>
      <li><strong>Downloads:</strong> 10673</li>
    </ul>
</details>

## Add your own package

If your package is on CRAN, you do not need to worry. It will be added
to this list automatically. If your package is *not* on CRAN but you
want to promote it here, you will need to submit a PR. The process is
very simple. All you need to do is add a new line to
`path-to-description.txt` with the path to your package DESCRIPTION in a
remote repository. The path must be a valid connection (on GitHub, this
requires linking to the raw content of DESCRIPTION). You can test that
the path works using `read.dcf(url(<path>))`.

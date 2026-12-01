---
title: "The Tower of Abstraction: What Lets Libraries Build on One Another"
document: P4034R0
date: 2026-11-30
intent: info
audience: WG21
reply-to:
  - "Mungo Gill <mungo.gill@me.com>"
  - "Ville Voutilainen <ville.voutilainen@gmail.com>"
  - "Nina Dinka Ranns <dinka.ranns@gmail.com>"
  - "Harry Bott <haroldjbott@gmail.com>"
  - "Vinnie Falco <vinnie.falco@gmail.com>"
---

## Abstract

Where libraries build on one another, their authors share one way to wait for I/O, one way to reach the network and one way to install code; C++ has neither standardised nor converged on single solutions for any of these three.

This paper calls the result of that sharing a tower of abstraction: an event loop at the bottom, then protocol libraries, then frameworks and service SDKs, each layer written by people who did not coordinate with the authors of the layers below. Studies of software reuse explain why stacking needs such agreements. The design records of Python, JavaScript, .NET, Swift and Rust show each language reaching them, either by standard or by converging on one library. Studies of C and C++ projects, developer surveys and the documentation of large C++ users in China, Russia and the United States show those users building separate stacks instead. The evidence is consistent with this account, but it does not show that the three agreements cause a tower to grow.

---

## Revision History

### R0: December 2026

- Initial version.

---

## 1. Introduction

A program that sends a question to a large language model needs at least an event loop, sockets, TLS, an HTTP client, a JSON parser and a client for the model's interface. In Rust each of these comes from a separate project, and each is built on the projects below it. The official Model Context Protocol (MCP) SDK for Rust, `rmcp`,<sup>[1]</sup> requires the Tokio runtime and uses the `reqwest` HTTP client for its HTTP transport; `reqwest` is built on `hyper`, which is built on Tokio (Figure 1).<sup>[2]</sup> The authors of these projects did not coordinate their designs. Each project could build on the others because all of them wait for I/O in the same way, reach the network through the same foundation and are installed in the same way.

```mermaid
flowchart TB
    subgraph rust [Rust: one tower, many projects]
        rmcp["rmcp (MCP SDK)"] --> reqwest
        %% Invisible link only places axum level with reqwest.
        rmcp ~~~ axum
        axum --> hyper
        reqwest --> hyper
        hyper --> tokio
        rmcp -.-> tokio
    end
    subgraph cpp [C++: separate stacks]
        beast["Beast, MySQL, Redis"] --> asio["Boost.Asio"]
        seastar["Seastar"]
        userver["userver"]
        brpc["brpc"]
    end
    %% Invisible links only stack the C++ box under the Rust box on one axis.
    tokio ~~~ beast
    tokio ~~~ seastar
    tokio ~~~ userver
    tokio ~~~ brpc
```

*Figure 1: Part of the Rust stack beneath the official MCP SDK, beside four C++ stacks that do not share an async type. An arrow points from a library to a library it is built on. The dotted arrow is rmcp's direct dependency on tokio. Rust dependencies are from crates.io on 30 November 2026; sources for the C++ stacks are in Appendix C.*

This paper calls such a stack a tower of abstraction. A tower is tall when people who have never met can each add a layer to it. The paper argues that three agreements make this possible:

1. **A shared async contract.** Every library waits for I/O in the same way, either through one standard type, such as a promise, task or future, or through threads cheap enough that every library can simply block.
2. **A common network foundation.** Libraries reach the network through the same foundation, which may be in the standard library or may be one library that the ecosystem has adopted.
3. **A common way to install code.** One command or one registry fetches a library together with its dependencies.

Sections 2 to 4 explain why stacking needs these agreements, how other languages reached them and where C++ stands. Sections 5 and 6 set out what the record suggests for C++ and the limits of the evidence.

---

## 2. Why Stacking Needs Shared Agreements

In 1995 Garlan, Allen and Ockerbloom described their attempt to build a software design environment from four existing packages. The task did not look difficult, "especially since all the subsystems were written in either C++ or C". They estimated that it would take six months and one person-year; it took two years and nearly five person-years.<sup>[3]</sup> Their most serious problem concerned the main thread of control. Three of the packages used an event loop, but "each package uses a different event loop". They wrote: "Each of these control loops is incompatible with the others."<sup>[3]</sup> To make the packages work together, the authors had to reverse-engineer one package's event loop and modify it to poll for another's events. They called the problem architectural mismatch: each package was sound, but each assumed that it controlled the program.

The remedy is an agreement at the point where the parts meet. In 1994 the US National Research Council described the Internet's protocol stack as "an hourglass, with the bearer service at the narrow waist", and explained the benefit: "Imposing this narrow point in the protocol stack isolates the application builder from the range of underlying network facilities, and the technology builder from the range of applications."<sup>[4]</sup> Szyperski made the same point about software components: "since the component and its clients are developed in mutual ignorance, it is the standardized contract that forms a common ground for successful interaction."<sup>[5]</sup>

The economics point the same way. Katz and Shapiro observed that when systems are incompatible, "the size of an individual system is the proper network measure".<sup>[6]</sup> A library written for one async framework can serve only that framework's users. They also noted that "the social benefits of compatibility are lower if compatibility is attempted after two incompatible systems have already been developed."<sup>[7]</sup>

The agreement works best when it is small. Beck argues that how widely a system built on a shared layer can be deployed is correlated with "the weakness, simplicity, generality, and resource limitation of that layer's specification".<sup>[8]</sup>

---

## 3. How Other Languages Settled the Three

Most languages with tall towers went through a period in which incompatible async libraries divided the ecosystem. Each ended that period in one of two ways: the language adopted a standard type, or the community adopted one library.

**Python.** In 2011 PEP 3153 observed that "there is a lack of compatibility between these libraries, which tends to make codebases very tightly coupled to the library they use".<sup>[9]</sup> Its successor, PEP 3156, brought asyncio to Python 3.4 in 2014 and explained: "The event loop is the place where most interoperability occurs." It added: "Ideally all third party frameworks would give up their own event loop implementation in favor of the standard implementation."<sup>[10]</sup> In 2018 Tornado, one of those frameworks, did so: "On Python 3, IOLoop is always a wrapper around the asyncio event loop."<sup>[11]</sup>

**JavaScript.** Before 2015 several promise libraries competed. The Promises/A+ specification, "An open standard for sound, interoperable JavaScript promises", gave them a common contract,<sup>[12]</sup> and ECMAScript 2015 made the promise part of the language.<sup>[13]</sup> Ryan Dahl, who created Node.js, later listed among his regrets: "I added promises to Node in June 2009 but foolishly removed them in February 2010." He added: "Today Node's many async APIs are aging badly due to this."<sup>[14]</sup> The same talk records that including npm in the Node.js distribution made it the de facto standard.<sup>[14]</sup>

**.NET.** Microsoft describes its two earlier asynchronous patterns as "no longer recommended for new development".<sup>[15]</sup> The Task-based Asynchronous Pattern, introduced in .NET Framework 4, "supersedes both APM and EAP".<sup>[16]</sup>

**Swift.** In 2016 the Swift server work group noted "the emergence of a number of Web Frameworks, including Kitura, Vapor, Perfect, and Zewo".<sup>[17]</sup> In 2018 Apple released SwiftNIO, which gave server software a shared networking foundation and its own future type.<sup>[18]</sup> Vapor moved onto it and reported "close to 15k LOC deleted so far".<sup>[19]</sup>

**Rust.** Rust stabilised the `Future` trait in July 2019 and `async`/`.await` in November 2019.<sup>[20]</sup><sup>[21]</sup> RFC 2592 put the trait in the standard library because the language feature needed it, but stated: "This RFC does not include any definition of an executor."<sup>[22]</sup> The community settled on Tokio, which at its 1.0 release in December 2020 committed to "providing a stable foundation for the ecosystem".<sup>[23]</sup> In 2025 async-std, the best-known alternative runtime, was discontinued.<sup>[24]</sup>

**Go and Java.** Neither has a future type at its centre. Goroutines make blocking cheap, so every Go library simply blocks. Rob Pike's 2012 account of Go's design covers its concurrency, its shared I/O interfaces and `go get`, which "downloads dependencies recursively".<sup>[25]</sup> Java took the same route with virtual threads in JDK 21, whose design document warns that asynchronous APIs "create a split world" of two representations of the same I/O operations.<sup>[26]</sup>

Table 1 summarises the three agreements in each language.

| Language | Shared async contract | Network foundation | Common way to install code |
|---|---|---|---|
| Python | asyncio event loop (Python 3.4, 2014)<sup>[27]</sup> | Standard library | PyPI and pip |
| JavaScript (Node.js) | `Promise` (ECMAScript 2015) | Built into Node.js | npm, bundled with Node.js since 2011<sup>[28]</sup> |
| C# (.NET) | `Task` (.NET Framework 4) | Standard library | NuGet |
| Java | Threads; virtual threads (JDK 21) | Standard library | Maven Central |
| Go | Goroutines | Standard library | `go get`; modules |
| Rust | `Future` trait (Rust 1.36, 2019) | Tokio (de facto; 1.0 in 2020) | Cargo and crates.io |
| Swift (servers) | SwiftNIO futures (2018); `async`/`await` (Swift 5.5, 2021)<sup>[29]</sup> | SwiftNIO (de facto) | Swift Package Manager (2016)<sup>[30]</sup> |
| C++ | Coroutines (C++20) and `std::execution::task` (C++26); libraries use more than 20 types (Appendix C) | None in the standard library | None shared: vcpkg, Conan and others |

*Table 1: The three agreements in eight languages. Sources are cited in this section or linked in the table.*

---

## 4. Where C++ Stands

This section takes the three agreements in turn and then looks at the top of the C++ tower.

### 4.1 The Async Contract

C++20 added coroutines to the language but no library type for using them. The documentation of Alibaba's async_simple library says: "But C++20 coroutines define only the syntax of coroutines; they do not define the related library" (Original: &#x4F46; C++20 &#x7684;&#x534F;&#x7A0B;&#x53EA;&#x5B9A;&#x4E49;&#x4E86;&#x534F;&#x7A0B;&#x7684;&#x8BED;&#x6CD5;&#xFF0C;&#x5E76;&#x6CA1;&#x6709;&#x5B9A;&#x4E49;&#x76F8;&#x5173;&#x7684;&#x5E93;&#x3002;).<sup>[31]</sup> Each framework therefore supplies its own type, and code written for one framework's type does not run under another's. Boost.Cobalt's documentation notes that "an asio::awaitable can only await and be awaited by other asio::awaitable".<sup>[32]</sup> Yandex's userver "uses its own coroutine scheduler, which is unknown to the C++ standard library".<sup>[33]</sup> In Seastar a thread "can only block on Seastar futures".<sup>[34]</sup> Appendix C lists the async types in use across C++ libraries.

Large C++ users have built their own runtimes. Baidu's RPC framework, brpc, carries its own M:N thread library, bthread.<sup>[35]</sup> A Tencent team has described the company as a whole: "In the past at Tencent, each business chose its own RPC framework, which led to a great variety of frameworks in use, some open-source and some developed in-house, numbering in the dozens" (Original: &#x4EE5;&#x524D;&#x5728;&#x817E;&#x8BAF;&#xFF0C;&#x90FD;&#x662F;&#x7531;&#x4E1A;&#x52A1;&#x81EA;&#x5DF1;&#x9009;&#x62E9; RPC &#x6846;&#x67B6;&#xFF0C;&#x9020;&#x6210;&#x5728;&#x7528;&#x7684;&#x6846;&#x67B6;&#x79CD;&#x7C7B;&#x7E41;&#x591A;&#xFF0C;&#x6709;&#x5F00;&#x6E90;&#x7684;&#xFF0C;&#x6709;&#x81EA;&#x7814;&#x7684;&#xFF0C;&#x8FBE;&#x6570;&#x5341;&#x79CD;&#x3002;).<sup>[36]</sup> The framework built to consolidate them, tRPC-Cpp, in turn "designed and implemented its own M:N coroutine called Fiber", which it describes as "similar to goroutines in the Go programming language".<sup>[37]</sup> Antony Polukhin of Yandex's userver team wrote: "In short, we have our own asynchronous drivers and asynchronous synchronisation primitives for practically everything" (Original: &Vcy; &ocy;&bcy;&shchcy;&iecy;&mcy;, &ucy; &ncy;&acy;&scy; &pcy;&rcy;&acy;&kcy;&tcy;&icy;&chcy;&iecy;&scy;&kcy;&icy; &pcy;&ocy;&dcy; &vcy;&scy;&iocy; &iecy;&scy;&tcy;&softcy; &scy;&vcy;&ocy;&icy; &acy;&scy;&icy;&ncy;&khcy;&rcy;&ocy;&ncy;&ncy;&ycy;&iecy; &dcy;&rcy;&acy;&jcy;&vcy;&iecy;&rcy;&ycy; &icy; &acy;&scy;&icy;&ncy;&khcy;&rcy;&ocy;&ncy;&ncy;&ycy;&iecy; &pcy;&rcy;&icy;&mcy;&icy;&tcy;&icy;&vcy;&ycy; &scy;&icy;&ncy;&khcy;&rcy;&ocy;&ncy;&icy;&zcy;&acy;&tscy;&icy;&jcy;.).<sup>[38]</sup>

C++26 adds `std::execution`, a framework of schedulers, senders and receivers for asynchronous work, adopted in June 2024,<sup>[39]</sup><sup>[40]</sup> and `std::execution::task`, a coroutine task type, adopted in June 2025.<sup>[41]</sup><sup>[42]</sup> Neither includes networking. Whether library authors adopt `std::execution::task` as a shared type is a question that field experience will answer.

### 4.2 The Network Foundation

C++ has no standard networking. A Networking Technical Specification based on Asio was published in 2018 but not merged into the standard,<sup>[43]</sup> and in February 2025 the committee's networking and library evolution groups voted to withdraw it.<sup>[44]</sup> In his history of C++, Stroustrup records of Asio: "Despite 13 years of heavy production use, it didn't make it into C++17."<sup>[45]</sup> In May 2026 the committee's Direction Group wrote: "The community has been waiting for well over a decade now to get standard support for networking." It added that, even with `std::execution`, "there is still no standard framework for run-of-the-mill networking tasks".<sup>[46]</sup>

Without a shared foundation, each stack carries its own protocol clients. Qi Yu (&#x7941;&#x5B87;), founder of the purecpp community, recalled: "In 2014 C++ did not even have a decent HTTP library, which languages such as Java and C# had long had" (Original: &#x5728;2014&#x5E74;&#xFF0C;C++&#x8FDE;&#x4E2A;&#x50CF;&#x6837;&#x7684;HTTP&#x5E93;&#x90FD;&#x6CA1;&#x6709;&#xFF0C;&#x800C;&#x8FD9;&#x5728;Java&#x3001;C#&#x7B49;&#x8BED;&#x8A00;&#x4E2D;&#x65E9;&#x5C31;&#x6709;&#x4E86;&#x3002;).<sup>[47]</sup> Microsoft's C++ REST SDK, which carried its own task type, was archived in June 2026; its notice suggests libcurl or Boost.Beast instead.<sup>[48]</sup>

### 4.3 The Way to Install Code

C++ has no common way to install code. A 2022 study of the 24,001 C and C++ repositories on GitHub with more than 100 stars found that "Only 1.8% of repositories ... adopt application-level package manager toolchains" and concluded: "There is no convention at present to use a package manager in the C/C++ ecosystem."<sup>[49]</sup> The same study found copied third-party code in 32.6 per cent of the repositories. In every Standard C++ Foundation developer survey from 2020 to 2024, "Managing libraries my application depends on" was the frustration that respondents most often rated a major pain, at 45 to 48 per cent (Appendix B).<sup>[50]</sup>

Sources in other languages say the same. The 2018 summary of a project to build a package manager for C++ users, selected by Japan's Information-technology Promotion Agency for its Mitou programme, says: "As things stand, it is as if C++ had no package manager, and because users must manage libraries themselves, C++ cannot be called an easy language for beginners" (Original: &#x3053;&#x306E;&#x307E;&#x307E;&#x3067;&#x306F;&#x3001;C++&#x306B;&#x306F;&#x30D1;&#x30C3;&#x30B1;&#x30FC;&#x30B8;&#x30DE;&#x30CD;&#x30FC;&#x30B8;&#x30E3;&#x304C;&#x5B58;&#x5728;&#x3057;&#x306A;&#x3044;&#x306E;&#x3068;&#x7B49;&#x3057;&#x304F;&#x3001;&#x30E6;&#x30FC;&#x30B6;&#x81EA;&#x3089;&#x304C;&#x30E9;&#x30A4;&#x30D6;&#x30E9;&#x30EA;&#x7BA1;&#x7406;&#x3092;&#x884C;&#x3046;&#x5FC5;&#x8981;&#x304C;&#x3042;&#x308B;&#x305F;&#x3081;&#x3001;C++&#x306F;&#x5165;&#x9580;&#x3057;&#x3084;&#x3059;&#x3044;&#x8A00;&#x8A9E;&#x3068;&#x306F;&#x8A00;&#x3048;&#x306A;&#x3044;&#x3002;).<sup>[51]</sup> A 2026 paper in the Chinese *Journal of Software* refers to "the long-standing problem of fragmented third-party library (TPL) management in the C/C++ language ecosystem" (Original: C/C++&#x8BED;&#x8A00;&#x751F;&#x6001;&#x4E2D;&#x957F;&#x671F;&#x5B58;&#x5728;&#x7684;TPL&#x7BA1;&#x7406;&#x788E;&#x7247;&#x5316;&#x95EE;&#x9898;).<sup>[52]</sup>

### 4.4 The Top of the Tower

The difference shows at the top of the tower. The official SDK lists of the Model Context Protocol, OpenAI, Anthropic and Google's Gemini interface name between four and ten languages each, and none includes C++.<sup>[1]</sup><sup>[53]</sup><sup>[54]</sup><sup>[55]</sup> Amazon and Google do maintain C++ SDKs for their cloud services, but each brings its own asynchronous machinery. In the AWS SDK for C++, "The application is notified that an asynchronous operation has finished when an associated callback function is invoked";<sup>[56]</sup> Google's C++ client libraries define their own future type (Appendix C).

The gap matters for adoption. In a study of why developers choose languages, Meyerovich and Rabkin found: "Open source libraries, existing code, and experience strongly influence developers when selecting a language for a project. Language features such as performance, reliability, and simple semantics do not."<sup>[57]</sup> Google's Chrome team gave a similar reason for supporting Rust: "Chrome relies heavily on third-party code, and we need to keep up with where that third-party investment is happening."<sup>[58]</sup>

---

## 5. What the Record Suggests for C++

The record of other languages does not prescribe a design, but it suggests an order and a size.

The async contract comes first, because the other two agreements are built on it. Tokio and hyper are built on Rust's `Future`, SwiftNIO's protocol libraries on its own future type and Tornado on asyncio. The route taken by Go and Java needs a runtime that C++ does not provide, and the large users described in Section 4 built such runtimes privately, each of which became a separate stack. The Java design document notes that other languages adopted syntactic coroutines because of "language-specific technical constraints (e.g., C++)".<sup>[26]</sup> C++ has those coroutines. What it lacks is a type that its libraries share.

The contract can be small. Rust standardised one trait and left executors to the ecosystem,<sup>[22]</sup> and Beck's argument in Section 2 points the same way. Rust also shows the cost of leaving the rest unsettled. Matthias Endler's review of its runtimes found that "Executor coupling is a big problem for async Rust as it breaks the ecosystem into silos".<sup>[59]</sup>

The network foundation can begin outside the standard. Tokio and SwiftNIO became foundations through adoption, not standardisation. What mattered was that one foundation was shared.

A common way to install code can come later. Go's ecosystem grew on `go get` before Go had versioned modules: by June 2020 only 35.9 per cent of 20,000 popular Go projects had moved to modules.<sup>[60]</sup> Swift shows the reverse. Its package managers compete, and Apple's own has no central repository; in 2021, 84.3 per cent of Swift libraries still used none.<sup>[61]</sup>

Timing matters. Katz and Shapiro's observation that compatibility is worth less when "attempted after two incompatible systems have already been developed" describes C++ today, where incompatible stacks already exist.<sup>[7]</sup>

---

## 6. Limits

The evidence has limits.

- **Association, not cause.** Ecosystems grow for many reasons, including corporate backing and new kinds of application such as mobile apps and machine learning, and nothing here isolates the three agreements from them.
- **Package counts.** Registry counts show no sharp change in growth when the agreements arrived (Appendix A). The argument rests on how libraries are built, not on counts.
- **Other C and C++ towers.** Tall C and C++ stacks exist where an operating-system distribution or a scientific community supplies the agreements. The 2022 study found that "System libraries on OS are the most important libraries for the C/C++ ecosystem",<sup>[49]</sup> and the Spack package manager reports scientific codes that "depend on specific versions of over 70 dependency libraries".<sup>[62]</sup> Such towers are tied to one platform or one community.
- **C.** C lacks all three agreements as well. Its libraries, such as OpenSSL, libcurl and SQLite, often form the lowest floors of other languages' towers. This paper does not examine C.
- **Convergence within C++.** Boost.Beast, Boost.MySQL and Boost.Redis all build on Asio (Figure 1). Baidu reports of brpc that "more and more companies are using it, including iQIYI, Bilibili, Xiaomi, Ant and others" (Original: &#x8D8A;&#x6765;&#x8D8A;&#x591A;&#x7684;&#x516C;&#x53F8;&#x5728;&#x4F7F;&#x7528;&#x5B83;&#xFF0C;&#x5305;&#x62EC;&#x7231;&#x5947;&#x827A;&#xFF0C;B&#x7AD9;&#xFF0C;&#x5C0F;&#x7C73;&#xFF0C;&#x8682;&#x8681;&#x7B49;).<sup>[63]</sup> Tencent's tRPC team attributes the number of RPC frameworks to business needs rather than to the language: "Personally I think it is mainly determined by the shape of the business" (Original: &#x4E2A;&#x4EBA;&#x89C9;&#x5F97;&#x4E3B;&#x8981;&#x8FD8;&#x662F;&#x4E1A;&#x52A1;&#x5F62;&#x6001;&#x51B3;&#x5B9A;&#x7684;&#x3002;).<sup>[36]</sup>
- **Surveys.** Use of C++ package managers is rising slowly (Appendix B). The Standard C++ Foundation survey's respondents select themselves, and 26 per cent of the JetBrains respondents were students.<sup>[64]</sup>

---

## 7. Conclusion

Libraries build on one another where their authors share one way to wait for I/O, one way to reach the network and one way to install code. Python, JavaScript, .NET, Rust, Go and Java have each settled all three, some by standard and some by converging on one library, and each has a tall tower. C++ has settled none of the three. Its large users have each built a stack of their own, and code written for one stack does not run on another. The record of other languages suggests that a C++ tower would begin with a small async contract that its libraries share.

---

## Acknowledgements

Vinnie Falco proposed the thesis of this paper and compiled the package-registry data used in Appendix A.

---

## Disclosure

- Mungo Gill works at the C++ Alliance, which sponsors Boost libraries including Boost.Beast, a library built on Boost.Asio, and develops the Capy and Corosio libraries for coroutine-based networking.
- Mungo Gill co-authored P4003R3, "A Minimal Coroutine Execution Model",<sup>[65]</sup> which proposes a coroutine execution model for C++.
- This paper was prepared with the assistance of generative tools, which were used for research and translation. Each quotation translated from Chinese, Japanese or Russian is followed by its original text. The author(s) is(are) responsible for the content.

---

\newpage

## Appendix A: Package Registry Counts

These counts are given for reference only. Registries count different units, so figures in different rows are not comparable, and growth in a count does not show what caused it. Each figure was checked against its source in November 2026. The last column of Table A1 applies one measure to every registry: the average number added per year between the two counts.

| Registry | Unit | Earlier count | Later count | Added per year |
|---|---|---|---|---:|
| crates.io (Rust) | crate | [20,313](https://raw.githubusercontent.com/shinaoka/rust_crate_count/main/output/crates_io_yearly_crate_counts.csv) (1 January 2019) | [214,603](https://raw.githubusercontent.com/shinaoka/rust_crate_count/main/output/crates_io_yearly_crate_counts.csv) (1 January 2026) | about 27,800 |
| npm (JavaScript) | package | [115,194](https://blog.npmjs.org/post/106746762635/npms-year-in-numbers-2014.html) (31 December 2014) | [379,000+](https://blog.npmjs.org/post/154387331670/the-right-tool-for-the-job-why-not-to-use-version.html) (December 2016) | about 130,000 |
| Packagist (PHP) | package | [300,000](https://blog.packagist.com/deprecating-composer-1-support/) (February 2021) | [484,735](https://packagist.org/statistics) (30 November 2026) | about 32,000 |
| DefinitelyTyped (TypeScript) | package | [4,413](https://alioth-lists.debian.net/pipermail/pkg-javascript-devel/2018-May/026354.html) (May 2018) | [8,006](https://doi.org/10.1145/3563305) (April 2022) | about 920 |
| vcpkg (C++) | port | [1,519](https://github.com/microsoft/vcpkg/releases/tag/2020.11) (November 2020) | [2,877](https://github.com/microsoft/vcpkg/releases/tag/2026.10.16) (October 2026) | about 230 |
| Conan Center (C++) | recipe | [1,200](https://blog.conan.io/2022/01/04/conan-stats-2021.html) (end of 2021) | [1,983](https://conan.io/center/recipes) (30 November 2026) | about 160 |

*Table A1: Counts at two dates for six registries.*

The crates.io dataset also gives the number of crates created in each year (Table A2). Rust stabilised `async`/`.await` in November 2019 and Tokio reached 1.0 in December 2020. Additions grew in every year, but their rate of growth did not rise at either point: additions grew faster in 2017 than in 2019 or 2020. The partial figure for 2026, 140,799 crates, already exceeds the totals for 2024 and 2025 combined. This paper does not attempt to explain that rise.

| Year | Crates created | Change on previous year |
|---|---:|---:|
| 2014 | 602 | - |
| 2015 | 2,629 | +336.7% |
| 2016 | 3,648 | +38.8% |
| 2017 | 5,572 | +52.7% |
| 2018 | 7,862 | +41.1% |
| 2019 | 11,716 | +49.0% |
| 2020 | 17,620 | +50.4% |
| 2021 | 20,384 | +15.7% |
| 2022 | 26,218 | +28.6% |
| 2023 | 33,665 | +28.4% |
| 2024 | 37,339 | +10.9% |
| 2025 | 54,515 | +46.0% |

*Table A2: Crates created on crates.io in each year, from the [shinaoka/rust_crate_count](https://raw.githubusercontent.com/shinaoka/rust_crate_count/main/output/crates_io_yearly_crate_counts.csv) dataset, which is derived from the crates.io database dump.*

For PyPI, Bommarito and Bommarito count 13,352 new packages in 2014, 17,355 in 2015 and 21,849 in 2016.<sup>[66]</sup> C and C++ libraries are more often obtained from operating-system distributions than from C++ registries. The 2022 study of GitHub repositories found 3,380 libraries in seven C and C++ registries combined,<sup>[49]</sup> and the index of C and C++ third-party library repositories in the 2026 *Journal of Software* paper has 26,870 entries from Debian against 1,561 from vcpkg.<sup>[52]</sup>

---

\newpage

## Appendix B: Survey Data

Table B1 gives results from the Standard C++ Foundation's annual developer survey. From 2020 to 2024 the survey asked "Which of these do you find frustrating about C++ development?", and "Managing libraries my application depends on" received the highest share of "major pain point" answers in every year, ahead of build times. The 2025 and 2026 surveys did not ask that question. The question on libraries reads "How do you manage your C++ 1st and 3rd party libraries?" and allows more than one answer.

| Survey | Managing libraries: major pain | Build times: major pain | Library source is part of my build | vcpkg | Conan |
|---|---:|---:|---:|---:|---:|
| [2020](https://isocpp.org/files/papers/CppDevSurvey-2020-04-summary.pdf) | 46.54% | 42.47% | 67.06% | 14.38% | 14.48% |
| [2021](https://isocpp.org/files/papers/CppDevSurvey-2021-04-summary.pdf) | 48.46% | 45.24% | 68.96% | 14.82% | 15.95% |
| [2022](https://isocpp.org/files/papers/CppDevSurvey-2022-summary.pdf) | 47.63% | 43.94% | 69.91% | 18.93% | 18.34% |
| [2023](https://isocpp.org/files/papers/CppDevSurvey-2023-summary.pdf) | 47.37% | 43.34% | 68.11% | 21.34% | 18.93% |
| [2024](https://isocpp.org/files/papers/CppDevSurvey-2024-summary.pdf) | 45.43% | 42.86% | 68.54% | 19.10% | 19.34% |
| [2025](https://isocpp.org/files/papers/CppDevSurvey-2025-summary.pdf) | not asked | not asked | 60.6% | 19.9% | 22.9% |
| [2026](https://isocpp.org/files/papers/CppDevSurvey-2026-summary.pdf) | not asked | not asked | 56.5% | 21.8% | 17.5% |

*Table B1: Standard C++ Foundation developer surveys, 2020 to 2026. Between 1,021 and 1,869 people answered each question. In 2026 the library question added answers including Git submodules (33.3 per cent) and CMake FetchContent (29.5 per cent), both of which also bring library source into the build.*

The 2025 and 2026 surveys include an AI-generated summary of answers to an open question about what respondents would change in C++. Both put package management first: "Standardized Package Management and Build System" in 2025<sup>[67]</sup> and "Standard package/dependency management, simpler build integration" in 2026.<sup>[68]</sup>

JetBrains surveyed 1,800 C++ developers in 22 countries for its 2025 report. Of them, 36 per cent manage libraries with a system package manager and 35 per cent include source code directly, against 11 per cent for vcpkg and 6 per cent for Conan.<sup>[64]</sup> Of the respondents, 26 per cent were students and 27 per cent were in mainland China, and JetBrains notes that its results may be skewed towards users of its products.

---

\newpage

## Appendix C: C++ Asynchronous Types and Runtimes

Table C1 lists asynchronous types and runtimes used by C++ libraries, with the library or framework that provides each.

| Type or runtime | Library or framework | Organisation | Source |
|---|---|---|---|
| `std::future` | C++ standard library (C++11) | ISO | [cppreference](https://en.cppreference.com/w/cpp/thread/future) |
| `std::execution::task` | C++ standard library (C++26) | ISO | [P3552R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3552r3.html) |
| `boost::future` | Boost.Thread | Boost | [Boost.Thread](https://www.boost.org/doc/libs/latest/doc/html/thread/synchronization.html) |
| `asio::awaitable` and completion handlers | Asio and Boost.Asio, on which [Boost.Beast](https://www.boost.org/doc/libs/latest/libs/beast/doc/html/beast/introduction.html), [Boost.MySQL](https://github.com/boostorg/mysql) and [Boost.Redis](https://github.com/boostorg/redis) build | Christopher Kohlhoff; Boost | [Asio](https://think-async.com/Asio/asio-1.30.2/doc/asio/reference/awaitable.html) |
| `boost::cobalt::task` | Boost.Cobalt | Boost | [Boost.Cobalt](https://www.boost.org/doc/libs/latest/libs/cobalt/doc/html/index.html) |
| `folly::SemiFuture`, `folly::Future`, `folly::coro::Task` | folly | Meta | [folly](https://github.com/facebook/folly) |
| `seastar::future` | Seastar | ScyllaDB | [Seastar](https://docs.seastar.io/master/tutorial.html) |
| `hpx::future` | HPX | STE&vert;&vert;AR Group | [HPX](https://github.com/STEllAR-GROUP/hpx) |
| `QFuture` | Qt | The Qt Company | [Qt](https://doc.qt.io/qt-6/qfuture.html) |
| `concurrency::task` | Parallel Patterns Library | Microsoft | [Microsoft Learn](https://learn.microsoft.com/en-us/cpp/parallel/concrt/reference/task-class) |
| `pplx::task` | C++ REST SDK (archived 2026) | Microsoft | [cpprestsdk](https://github.com/microsoft/cpprestsdk) |
| `IAsyncAction` and `IAsyncOperation` coroutines | C++/WinRT | Microsoft | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/concurrency) |
| `wil::task` | Windows Implementation Libraries | Microsoft | [WIL pull request 201](https://github.com/microsoft/wil/pull/201) |
| `cppcoro::task` | cppcoro | Lewis Baker | [cppcoro](https://github.com/lewissbaker/cppcoro) |
| `unifex::task` | libunifex | Meta | [libunifex](https://github.com/facebookexperimental/libunifex) |
| `google::cloud::future` | Google Cloud C++ client libraries | Google | [Google Cloud](https://docs.cloud.google.com/cpp/docs/reference/common/latest) |
| `engine::TaskWithResult` | userver | Yandex | [userver](https://userver.tech/d8/d00/md_en_2userver_2intro.html) |
| bthread (M:N threads) | brpc | Baidu; Apache Software Foundation | [brpc](https://github.com/apache/brpc/blob/master/docs/en/bthread.md) |
| libco coroutines | libco | Tencent | [libco](https://github.com/Tencent/libco) |
| Fiber (M:N coroutines) | tRPC-Cpp | Tencent | [tRPC-Cpp](https://github.com/trpc-group/trpc-cpp/blob/main/docs/en/fiber.md) |
| `async_simple::coro::Lazy` | async_simple | Alibaba | [async_simple](https://github.com/alibaba/async_simple) |
| Tasks, series and parallels | C++ Workflow | Sogou | [Workflow](https://github.com/sogou/workflow) |

*Table C1: Asynchronous types and runtimes in C++ libraries.*

---

\newpage

## References

[1] [Model Context Protocol](https://modelcontextprotocol.io/docs/sdk) - "SDKs" (Model Context Protocol, 2026).

[2] [crates.io](https://crates.io/) - "crates.io: Rust Package Registry" (2026).

[3] [IEEE Software](https://doi.org/10.1109/52.469757) - "Architectural Mismatch: Why Reuse Is So Hard" (David Garlan, Robert Allen, John Ockerbloom, 1995).

[4] [National Academies Press](https://doi.org/10.17226/4755) - "Realizing the Information Future: The Internet and Beyond" (National Research Council, 1994).

[5] [STJA '98](http://oberon2005.oberoncore.ru/paper/cs1999.pdf) - "Components vs. Objects vs. Component Objects" (Clemens Szyperski, 1998).

[6] [American Economic Review](https://www.jstor.org/stable/1814809) - "Network Externalities, Competition, and Compatibility" (Michael L. Katz, Carl Shapiro, 1985).

[7] [Journal of Economic Perspectives](https://doi.org/10.1257/jep.8.2.93) - "Systems Competition and Network Effects" (Michael L. Katz, Carl Shapiro, 1994).

[8] [Communications of the ACM](https://doi.org/10.1145/3274770) - "On the Hourglass Model" (Micah Beck, 2019).

[9] [PEP 3153](https://peps.python.org/pep-3153/) - "Asynchronous IO support" (Laurens Van Houtven, 2011).

[10] [PEP 3156](https://peps.python.org/pep-3156/) - "Asynchronous IO Support Rebooted: the 'asyncio' Module" (Guido van Rossum, 2012).

[11] [Tornado](https://www.tornadoweb.org/en/stable/releases/v5.0.0.html) - "What's new in Tornado 5.0" (Tornado project, 2018).

[12] [Promises/A+](https://promisesaplus.com/) - "Promises/A+" (Promises/A+ organization, 2014).

[13] [Ecma International](https://262.ecma-international.org/6.0/) - "ECMAScript 2015 Language Specification" (Ecma International, 2015).

[14] [tinyclouds.org, archived copy](https://web.archive.org/web/20190414195248/https://tinyclouds.org/jsconf2018.pdf) - "Design Mistakes in Node" (Ryan Dahl, 2018).

[15] [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/) - "Asynchronous programming patterns" (Microsoft, 2026).

[16] [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/interop-with-other-asynchronous-patterns-and-types) - "Interop with Other Asynchronous Patterns and Types" (Microsoft, 2021).

[17] [Swift.org](https://www.swift.org/blog/server-api-workgroup/) - "Server APIs Work Group" (Chris Bailey, 2016).

[18] [GitHub](https://github.com/apple/swift-nio) - "SwiftNIO" (Apple, 2018).

[19] [Michael Tsai](https://mjtsai.com/blog/2018/03/01/swiftnio/) - "SwiftNIO" (Michael Tsai, 2018).

[20] [Rust Blog](https://blog.rust-lang.org/2019/07/04/Rust-1.36.0/) - "Announcing Rust 1.36.0" (The Rust Release Team, 2019).

[21] [Rust Blog](https://blog.rust-lang.org/2019/11/07/Rust-1.39.0/) - "Announcing Rust 1.39.0" (The Rust Release Team, 2019).

[22] [The Rust RFC Book](https://rust-lang.github.io/rfcs/2592-futures.html) - "2592-futures" (Aaron Turon, 2019).

[23] [Tokio](https://tokio.rs/blog/2020-12-tokio-1-0) - "Announcing Tokio 1.0" (Carl Lerche, 2020).

[24] [GitHub](https://github.com/async-rs/async-std) - "async-std has been discontinued; use smol instead" (async-std project, 2025).

[25] [Go](https://go.dev/talks/2012/splash.article) - "Go at Google: Language Design in the Service of Software Engineering" (Rob Pike, 2012).

[26] [OpenJDK](https://openjdk.org/jeps/444) - "JEP 444: Virtual Threads" (Ron Pressler, Alan Bateman, 2023).

[27] [Python.org](https://www.python.org/downloads/release/python-340/) - "Python Release Python 3.4.0" (Python Software Foundation, 2014).

[28] [Node.js](https://nodejs.org/en/blog/release/v0.6.3) - "Node.js 0.6.3" (Node.js project, 2011).

[29] [Swift.org](https://www.swift.org/blog/swift-5.5-released/) - "Swift 5.5 Released!" (Swift.org, 2021).

[30] [Swift.org](https://www.swift.org/blog/swift-3.0-released/) - "Swift 3.0 Released!" (Ted Kremenek, 2016).

[31] [async_simple documentation, in Chinese](https://alibaba.github.io/async_simple/docs.cn/%E6%97%A0%E6%A0%88%E5%8D%8F%E7%A8%8B.html) - "&#x65E0;&#x6808;&#x534F;&#x7A0B;" [Stackless coroutines] (Alibaba, undated).

[32] [Boost](https://www.boost.org/doc/libs/latest/libs/cobalt/doc/html/index.html) - "boost.cobalt" (Klemens Morgenstern, 2023).

[33] [userver](https://userver.tech/d8/d00/md_en_2userver_2intro.html) - "The Basics" (Yandex, undated).

[34] [Seastar](https://docs.seastar.io/master/tutorial.html) - "Asynchronous Programming with Seastar" (Nadav Har'El, Avi Kivity, undated).

[35] [Apache brpc](https://github.com/apache/brpc/blob/master/docs/en/bthread.md) - "bthread" (Apache brpc project, undated).

[36] [Tencent News, in Chinese](https://news.qq.com/rain/a/20231117A03RR500) - "&#x817E;&#x8BAF;&#x91CD;&#x590D;&#x9020;&#x8F6E;&#x5B50;&#xFF1F;&#x6211;&#x4EEC;&#x771F;&#x7684;&#x9700;&#x8981;&#x8FD9;&#x4E48;&#x591A;RPC&#x6846;&#x67B6;&#x5417;&#xFF1F;" [Is Tencent reinventing the wheel? Do we really need so many RPC frameworks?] (OSCHINA, interview with the Tencent tRPC team, 2023).

[37] [tRPC-Cpp Fiber documentation](https://github.com/trpc-group/trpc-cpp/blob/main/docs/en/fiber.md) (Tencent, undated).

[38] [Habr, in Russian](https://habr.com/ru/companies/yandex/articles/647853/) - "&Acy;&ncy;&acy;&tcy;&ocy;&mcy;&icy;&yacy; &acy;&scy;&icy;&ncy;&khcy;&rcy;&ocy;&ncy;&ncy;&ycy;&khcy; &fcy;&rcy;&iecy;&jcy;&mcy;&vcy;&ocy;&rcy;&kcy;&ocy;&vcy; &vcy; &Scy;++ &icy; &dcy;&rcy;&ucy;&gcy;&icy;&khcy; &yacy;&zcy;&ycy;&kcy;&acy;&khcy;" [The anatomy of asynchronous frameworks in C++ and other languages] (Antony Polukhin, 2022).

[39] [P2300R10](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2300r10.html) - "std::execution" (Micha&lstrok; Dominiak, Georgy Evtushenko, Lewis Baker, Lucian Radu Teodorescu, Lee Howes, Kirk Shoop, Michael Garland, Eric Niebler, Bryce Adelstein Lelbach, 2024).

[40] [N4985](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/n4985.pdf) - "WG21 June 2024 Hybrid meeting Minutes of Meeting" (Nina Dinka Ranns, 2024).

[41] [P3552R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/p3552r3.html) - "Add a Coroutine Task Type" (Dietmar K&uuml;hl, Maikel Nadolski, 2025).

[42] [N5016](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5016.pdf) - "WG21 June 2025 Sofia Hybrid meeting Minutes of Meeting" (Nina Dinka Ranns, 2025).

[43] [ISO](https://www.iso.org/standard/64030.html) - "ISO/IEC TS 19216:2018 Programming Languages - C++ Extensions for Networking" (ISO/IEC JTC 1/SC 22, 2018).

[44] [N5007](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2025/n5007.pdf) - "WG21 February 2025 Hybrid meeting Minutes of Meeting" (Nina Dinka Ranns, 2025).

[45] [Proceedings of the ACM on Programming Languages](https://doi.org/10.1145/3386320) - "Thriving in a Crowded and Changing World: C++ 2006-2020" (Bjarne Stroustrup, 2020).

[46] [P5000R1](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p5000r1.pdf) - "Direction for ISO C++29" (Jeff Garland, Paul McKenney, Roger Orr, Bjarne Stroustrup, Daveed Vandevoorde, Michael Wong, 2026).

[47] [Tencent News, in Chinese](https://news.qq.com/rain/a/20220920A05B7I00) - "&#x8D8A;&#x6765;&#x8D8A;&#x50CF;&#x65B0;&#x8BED;&#x8A00;&#x7684; C++&#xFF0C;&#x6211;&#x4E0E;&#x5B83;&#x7ED3;&#x7F18;&#x3001;&#x75F4;&#x8FF7;&#x3001;&#x6DF1;&#x8015;&#x7684; 14 &#x5E74;&#xFF01;" [C++, more and more like a new language: my 14 years of meeting it, being absorbed by it and working deeply in it] (Qi Yu, 2022).

[48] [GitHub](https://github.com/microsoft/cpprestsdk) - "The C++ REST SDK" (Microsoft, 2026).

[49] [ASE 2022](https://doi.org/10.1145/3551349.3560432) - "Towards Understanding Third-party Library Dependency in C/C++ Ecosystem" (Wei Tang, Zhengzi Xu, Chengwei Liu, Jiahui Wu, Shouguo Yang, Yi Li, Ping Luo, Yang Liu, 2022).

[50] [Standard C++ Foundation](https://isocpp.org/files/papers/CppDevSurvey-2024-summary.pdf) - "2024 Annual C++ Developer Survey 'Lite'" (Standard C++ Foundation, 2024).

[51] [IPA, in Japanese](https://www.ipa.go.jp/jinzai/mitou/it/2018/gaiyou_t-2.html) - "&#x672A;&#x8E0F;IT&#x4EBA;&#x6750;&#x767A;&#x6398;&#x30FB;&#x80B2;&#x6210;&#x4E8B;&#x696D;&#xFF1A;2018&#x5E74;&#x5EA6;&#x63A1;&#x629E;&#x30D7;&#x30ED;&#x30B8;&#x30A7;&#x30AF;&#x30C8;&#x6982;&#x8981;&#xFF08;&#x677E;&#x4E95;PJ&#xFF09;" [Mitou IT talent programme: summary of a project selected in 2018 (Matsui project)] (Information-technology Promotion Agency, Japan, undated).

[52] [Journal of Software, in Chinese](https://www.jos.org.cn/html/7587.htm) - "CAnalyzer: &#x9762;&#x5411;C/C++&#x6E90;&#x4EE3;&#x7801;&#x7684;&#x8F6F;&#x4EF6;&#x6210;&#x5206;&#x5206;&#x6790;&#x6280;&#x672F;" [CAnalyzer: software composition analysis for C/C++ source code] (Xu Meiqiu, Wang Shujing, Wang Ying, Yu Hai, Zhu Zhiliang, 2026).

[53] [OpenAI](https://developers.openai.com/api/docs/libraries) - "SDKs and CLI" (OpenAI, 2026).

[54] [Anthropic](https://platform.claude.com/docs/en/cli-sdks-libraries/overview) - "SDKs, CLI, and libraries" (Anthropic, 2026).

[55] [Google AI Studio](https://aistudio.google.com/docs/libraries) - "Gemini API libraries" (Google, 2026).

[56] [Amazon Web Services](https://docs.aws.amazon.com/sdk-for-cpp/v1/developer-guide/async-methods.html) - "Asynchronous programming using the AWS SDK for C++" (Amazon Web Services, 2026).

[57] [OOPSLA 2013](https://doi.org/10.1145/2509136.2509515) - "Empirical Analysis of Programming Language Adoption" (Leo A. Meyerovich, Ariel S. Rabkin, 2013).

[58] [Google Online Security Blog](https://security.googleblog.com/2023/01/supporting-use-of-rust-in-chromium.html) - "Supporting the Use of Rust in the Chromium Project" (Dana Jansens, 2023).

[59] [corrode](https://corrode.dev/blog/async/) - "The State of Async Rust: Runtimes" (Matthias Endler, 2024).

[60] [ICSE 2021](https://doi.org/10.1109/ICSE43902.2021.00022) - "Hero: On the Chaos When PATH Meets Modules" (Ying Wang, Liang Qiao, Chang Xu, Yepang Liu, Shing-Chi Cheung, Na Meng, Hai Yu, Zhiliang Zhu, 2021).

[61] [PeerJ Computer Science](https://doi.org/10.7717/peerj-cs.2617) - "The impact of new package managers on the library dependency ecosystem" (Kristiina Rahkema, Dietmar Pfahl, Rudolf Ramler, 2024).

[62] [SC15](https://doi.org/10.1145/2807591.2807623) - "The Spack Package Manager: Bringing Order to HPC Software Chaos" (Todd Gamblin, Matthew LeGendre, Michael R. Collette, Gregory L. Lee, Adam Moody, Bronis R. de Supinski, Scott Futral, 2015).

[63] [Baidu, in Chinese](https://ai.baidu.com/support/news?action=detail&id=2333) - "&#x4E24;&#x5927;&#x5F00;&#x6E90;&#x5E73;&#x53F0;&#x3001;&#x4E5D;&#x4E2A;&#x6350;&#x8D60;&#x9879;&#x76EE;&#xFF0C;&#x8D70;&#x8FDB;&#x767E;&#x5EA6;&#x5F00;&#x6E90;&#x7684;2020" [Two major open-source platforms and nine donated projects: Baidu open source in 2020] (Baidu, 2021).

[64] [JetBrains](https://lp.jetbrains.com/the-state-of-cpp-2025/) - "The State of C++ 2025" (JetBrains, 2025).

[65] [P4003R3](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4003r3.pdf) - "A Minimal Coroutine Execution Model" (Vinnie Falco, Steve Gerbino, Mungo Gill, 2026).

[66] [arXiv](https://arxiv.org/abs/1907.11073) - "An Empirical Analysis of the Python Package Index (PyPI)" (Ethan Bommarito, Michael Bommarito, 2019).

[67] [Standard C++ Foundation](https://isocpp.org/files/papers/CppDevSurvey-2025-summary.pdf) - "2025 Annual C++ Developer Survey 'Lite'" (Standard C++ Foundation, 2025).

[68] [Standard C++ Foundation](https://isocpp.org/files/papers/CppDevSurvey-2026-summary.pdf) - "2026 Annual C++ Developer Survey 'Lite'" (Standard C++ Foundation, 2026).

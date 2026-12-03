# picojson-hardened (Modern Memory-Safe C++20 Drop-in Replacement)

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


[![Tests](https://img.shields.io/badge/tests-113%2F113%20passed-brightgreen.svg)]()
[![Memory Safety](https://img.shields.io/badge/memory--safety-100%25%20RAII-blue.svg)]()
[![Allocations](https://img.shields.io/badge/new%2Fdelete-ZERO-success.svg)]()
[![License](https://img.shields.io/badge/license-2--Clause%20BSD-lightgrey.svg)](LICENSE)
[![Sponsor](https://img.shields.io/badge/sponsor-GitHub%20Sponsors-pink.svg)](https://github.com/sponsors/coboliqcom)

A hardened, memory-safe, modern C++17/C++20 drop-in replacement for [kazuho/picojson](https://github.com/kazuho/picojson), eliminating 100% of raw heap pointers, manual `new`/`delete` allocations, and memory leak vectors while preserving 100% API compatibility and passing 113/113 test vectors.

---

## Executive Summary: The C++98 Memory Trap

Original `picojson` was designed in the C++98 era when `union` could not store types with non-trivial constructors (such as `std::string` or `std::vector`). To work around this, the original library stored **raw heap pointers inside a tagged union**:

```cpp
// ORIGINAL picojson.h (Legacy C++98):
union _storage {
  bool boolean_;
  double number_;
  std::string *string_;  // Raw heap pointer!
  array *array_;          // Raw heap pointer!
  object *object_;        // Raw heap pointer!
};

// Required manual heap allocation across 20 constructors:
u_.string_ = new std::string(s);
u_.array_  = new array(a);

// And manual deallocation in switch statements:
switch (type_) {
  case string_type: delete u_.string_; break;
  case array_type:  delete u_.array_;  break;
  case object_type: delete u_.object_; break;
}
```

### The Architectural Flaws:
1. **Memory Leaks on Exception:** If an exception is thrown during JSON tree parsing or copy construction, unfreed nodes leak memory immediately.
2. **Double-Free Hazards:** Shallow copies or mismatched destructor switches cause immediate crashes.
3. **Heap Fragmentation:** Allocating a separate heap buffer for every single string and array node degrades CPU cache locality.

---

## The Hardened Solution: C++20 `std::variant` & RAII

`picojson-hardened` replaces the fragile tagged union with type-safe, bounds-checked **`std::variant`**:

```cpp
// picojson-hardened (Modern C++17/C++20):
#include <variant>

using _storage = std::variant<
  null,
  bool,
  double,
  std::string,
  array,
  object
#ifdef PICOJSON_USE_INT64
  , int64_t
#endif
>;
```

### Hardening Metrics Comparison

| Metric | Original `picojson.h` (C++98) | `picojson-hardened` (C++20) | Improvement |
| :--- | :---: | :---: | :---: |
| **Heap `new` Calls** | 20 | **0** | **-100% (Zero manual heap allocations)** |
| **Destructor `delete` Calls** | 15 | **0** | **-100% (Zero manual deallocations)** |
| **Raw Heap Pointers in AST** | 3 (`string*`, `array*`, `object*`) | **0** | **-100%** |
| **Destructor & Copy/Move Boilerplate** | ~120 lines | `= default;` (Rule of Zero) | Clean RAII |
| **Memory Leak Vector Risk** | High | **Zero (Automatic Stack/Variant Cleanup)** | Safe |
| **Test Suite Parity** | 113 / 113 | **113 / 113 PASSED** | **100% Passing** |

---

## Verification & Building

The test suite exercises all 113 test vectors including deep comparisons, NaN/Inf rejection, Unicode surrogate pairs, and pretty serialization.

### Compile and Run Tests (MSVC):
```cmd
cl /std:c++17 /EHsc /W3 test.cc picotest/picotest.c /Fe:test.exe
test.exe
```

Output:
```text
ok 1 - picojson::value(true)
ok 2 - picojson::value(false)
...
ok 112 - that contains null
ok 113 - should fail
1..113
```

---

## Usage

Drop `picojson.h` into your project. It is 100% header-only and works as a direct replacement for original `picojson`:

```cpp
#include "picojson.h"

picojson::value v;
std::string json = "{\"name\": \"hardened\", \"safe\": true}";
std::string err = picojson::parse(v, json);

if (err.empty() && v.is<picojson::object>()) {
    std::cout << v.get("name").get<std::string>() << std::endl;
}
```

---

## Enterprise Code Modernization & Hardening

Need to deterministically harden or lift legacy C/C++ codebases to **Safe Rust (`#![forbid(unsafe_code)]`)** or **Pure Safe Go**?

* **DecodeIQ Vending Machine:** Instant, self-service AST code modernization and hardening tool:  
  -> [https://coboliq.com/decodeiq/](https://coboliq.com/decodeiq/)
* **Support & Sponsorship:** Support our ongoing open-source memory safety work:  
  -> [GitHub Sponsors @coboliqcom](https://github.com/sponsors/coboliqcom)

---

## License

Original code Copyright (c) 2009-2010 Cybozu Labs, Inc., Copyright (c) 2011-2014 Kazuho Oku.  
Hardened & modernized by **CobolIQ / DecodeIQ High-Assurance Systems Team**.  
Licensed under the 2-Clause BSD License (see [LICENSE](LICENSE)).

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->

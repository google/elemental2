# This package contains the harcoded source for Promise API.
# This API is hard to generate automaticaly with the JsInterop generator
# and the resulting API is not user friendly

load("@google_bazel_common//tools/javadoc:javadoc.bzl", "javadoc_library")
load("@jsinterop_base//:process_srcs.bzl", "process_srcs")
load("@jsinterop_generator//:jsinterop_generator_import.bzl", "jsinterop_generator_import")

package(
    default_applicable_licenses = ["//:license"],
    default_visibility = [
        "//:__subpackages__",
    ],
    # Apache2
    licenses = ["notice"],
)

jsinterop_generator_import(
    name = "promise",
    srcs = glob(["*.java"]),
    enable_jspecify_support = True,
    generate_j2wasm_build_test = True,
    generate_j2wasm_library = True,
    gwt_module_name = "elemental2.promise.Promise",
    gwt_xml = "Promise.gwt.xml",
    j2wasm_srcs = [":processed_j2wasm_srcs"],
    types_mapping_files = ["promise.types"],
)

process_srcs(
    name = "processed_j2wasm_srcs",
    srcs = glob(["*.java"]),
    outs = ["promise-j2wasm.srcjar"],
    markers = ["J2WASM_ONLY"],
)

javadoc_library(
    name = "promise-javadoc",
    srcs = glob(["*.java"]),
    tags = [
        "manual",
        "notap",
    ],
    deps = [
        "@j2cl//:jsinterop-annotations",
        "@jsinterop_base//:jsinterop-base",
        "@jsinterop_generator//third_party:jspecify_annotations",
    ],
)

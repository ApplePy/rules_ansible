load("//ansible:ansible_defs.bzl", "ansible_module", "ansible_module_util", "ansible_plugin")

exports_files(["rando.yml"])

ansible_module(
    name = "mod1",
    src = "mod1.py",
    visibility = ["//visibility:public"],
    deps = [
        ":testing",
        ":testing2",
    ],
)

ansible_module_util(
    name = "testing",
    srcs = [
        "file.txt",
    ],
    deps = [
        ":testing2",
    ]
)

ansible_module_util(
    name = "testing2",
    srcs = ["file2.txt"],
    deps = [":plugin"],
)

ansible_plugin(
    name = "plugin",
    srcs = ["test.py"],
    type = "action",
)

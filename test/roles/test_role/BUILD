load("//ansible:ansible_defs.bzl", "ansible_role")

package(default_visibility = ["//visibility:public"])

ansible_role(
    name = "test_role",
    files = ["//test/role_only:role_dep.text"],
    tasks = glob(["tasks/**"]) + ["//test:rando.yml"],
    deps = [
        "//test:mod1",
        "//test/roles/test_role/library:hello_world",
    ],
)

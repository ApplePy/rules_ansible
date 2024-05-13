load("//ansible:ansible_defs.bzl", "ansible_playbook")

ansible_playbook(
    name = "test_playbook",
    src = "master.yml",
    files = ["inventory.yml"],
    deps = [
        "//test:mod1",
        "//test/roles/test_role",
    ],
)

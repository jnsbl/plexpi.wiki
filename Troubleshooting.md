# Troubleshooting

## Common error messages

```
PLAY [plexpi] ******************************************************************************************************

TASK [Gathering Facts] *********************************************************************************************
fatal: [plexpi]: FAILED! => {"changed": false, "module_stderr": "Shared connection to 192.168.100.181 closed.\r\n", 
"module_stdout": "Traceback (most recent call last):\r\n  File \"/tmp/ansible_PgyB1I/ansible_module_setup.py\", 
line 125, in <module>\r\n    from ansible.module_utils.basic import AnsibleModule\r\n  File \"/tmp/ansible_PgyB1I/
ansible_modlib.zip/ansible/module_utils/basic.py\", line 114, in <module>\r\nValueError: bad marshal data (string 
ref out of range)\r\n", "msg": "MODULE FAILURE", "rc": 1}
  to retry, use: --limit @/Users/jnsbl/code/hobby/plexpi/main.retry

PLAY RECAP *********************************************************************************************************
plexpi                     : ok=0    changed=0    unreachable=0    failed=1
```
The compiled version of a Python module (a `.pyc` file) is corrupt.

You can remove all `.pyc` files and they will be recreated automatically. Run the following command on the Raspberry Pi to do that:

```
sudo find /usr -name '*.pyc' -delete
```
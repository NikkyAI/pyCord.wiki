Traceback (most recent call last):
  File "/home/nikky/PycharmProjects/pyCord/libcord/_libcord.py", line 246, in execute
    ret = func(**arguments)
  File "/home/nikky/PycharmProjects/pyCord/libcord/modules/test.py", line 39, in test_auth
    print(f"testing auth module: username: {user.username}")
AttributeError: 'NoneType' object has no attribute 'username'
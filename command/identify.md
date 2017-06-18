testing auth module
Traceback (most recent call last):
  File "/home/nikky/PycharmProjects/pyCord/libcord/_libcord.py", line 230, in execute
    ret = func(**arguments)
  File "/home/nikky/PycharmProjects/pyCord/libcord/modules/test.py", line 39, in test_auth
    cord.auth.identify(auth_req=AuthRequest(name=context.message.username, account=context.message.account))
  File "/home/nikky/PycharmProjects/pyCord/libcord/authenticator.py", line 57, in identify
    text: str = json.dumps(auth_req)
  File "/usr/lib/python3.6/json/__init__.py", line 231, in dumps
    return _default_encoder.encode(obj)
  File "/usr/lib/python3.6/json/encoder.py", line 199, in encode
    chunks = self.iterencode(o, _one_shot=True)
  File "/usr/lib/python3.6/json/encoder.py", line 257, in iterencode
    return _iterencode(o, 0)
  File "/usr/lib/python3.6/json/encoder.py", line 180, in default
    o.__class__.__name__)
TypeError: Object of type 'AuthRequest' is not JSON serializable
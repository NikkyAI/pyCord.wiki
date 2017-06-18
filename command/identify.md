testing auth module
Traceback (most recent call last):
  File "/home/nikky/PycharmProjects/pyCord/libcord/_libcord.py", line 230, in execute
    ret = func(**arguments)
  File "/home/nikky/PycharmProjects/pyCord/libcord/modules/test.py", line 39, in test_auth
    cord.auth.identify(auth_req=AuthRequest(name=context.message.username, account=context.message.account))
  File "/home/nikky/PycharmProjects/pyCord/libcord/authenticator.py", line 58, in identify
    self.send(username="botmaster", message=Message(text=text,gateway=self.gateway))
TypeError: send() got an unexpected keyword argument 'username'
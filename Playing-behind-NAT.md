Sometimes corporate firewalls forbid external UDP ports to be used to receive responses or to be used over some time limit.

Usual gamers: Q_client  <--- UDP Internet --->  Q_server
NAT gamers:  Q_client <-UDP-> Q_client_proxy <--- TCP Internet ---> Q_server_proxy <-UDP-> Q_server

Q_client_proxy runs localy and used to proxy all UDP requests to the q server.
Q_server_proxy represents client localy on the server side.


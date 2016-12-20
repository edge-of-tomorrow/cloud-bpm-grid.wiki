Business Central and Process Server are secured by Authentication Server, Keycloak. The authentication server contains 4 users by default:

1. **communicator** - a user account communicating between Business Central and Process Server
2. **ibek:'ibek1234;'** - admin user who is member of CCTasks group (will receive every email notification upon activating a new task)
3. **mary:'mary1234;'** - analyst user who models processes and modifies business rules
4. **john:'john1234;'** - 'runtime' user who starts the processes and completes tasks
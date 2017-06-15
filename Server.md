The Server has been entirely constructed in C and communicate with the AI client and the GUI client
***
## SERVER'S COMMAND
***
### Descriptions
The server is composed of two principles parts the GUI command part and the AI command part.

The commands are fully described in the 4894 RFC , you can find it here :

https://intra.epitech.eu/module/2016/B-PSU-335/BDX-4-1/acti-239473/project/file/graphical-client-protocol/protocole-client-graphique.pdf

### Commands
The server has use of a function pointer (very useful for dealings the multiple commands)
```c
typedef int (*funt_t)(t_server *server, Socket sock, char *cmd);
```
The commands MUST use the t_command structure.
```c
typedef struct s_command
{
 const char   *cmd; /*The command itself is contain here*/
 const size_t len;  /*The length of the command*/
 const func_t exec; /*The function pointer that we saw earlier*/
}              t_command;
```
### Network
The communication between the different parts is possible with the sockets implementations. Its implementation is pretty safe and can be used without any problems, we recommend you to read the RFC's command before any use.

The server has use of a circular buffer for dealing with the multiples commands safely it is defined in the structure bellow.

```c
struct                  s_circular                                              
{                                                                               
  bool                  remains;                    /*indicate if a commands is not fully read/write*/                                                
  int                   pos;                        /*the actual read/write position*/                                               
  int                   len;                        /*the length of the command*/                                               
  char                  buffer[BUFFER_MAX_SIZE];    /*the maximum size of the circular buffer*/                            
};
```

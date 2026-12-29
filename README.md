# mvno-platform-architecture (DRAFT)
This repository present a full web new design for an IT system between mvno and telecom infra based on Web API and Front App.

~~~
                         T E L E C O M    O P E R A T O R     P L A T F O R M     F O R     M V N O S




     ║         +-----------------------------------+          ║              +------------------------------+
     ║         | operator-service.cli              |          ║              | operator.administration.front| ◂------------- internal access for management
     ║         +-----------------------------------+          ║              +------------------------------+
     ║                                                        ║                          |
     ║                                                        ║                          ▼
 mvno-calls    +-----------------------------------+          ║              +------------------------------+   
 ----║-------▸ | operator-service-registry.api     | ---------║------------▸ | operator-identity.api        |
 ◂---║-------- +-----------------------------------+          ║              +------------------------------+
     ║                      ▲                                 ║                          ▲       
     ║                      |                                 ║                          | 
     ║                      |                                 ║    +---------------------+ 
     ║                      |                                 ║    |                      
     ║                      |                                 ║    |         +------------------------------+      
     ║                      |                                 ║    |         |       operator.cli           | 
     ║                      |                                 ║    |         +------------------------------+ 
     ║                      |                                 ║    |                     
     ║                      |                                 ║    |         +------------------------------+      +----------------------------------+  
     ║                      |                                 ║    +-------▸ | operator-dispatcher.api      |      | operator-transaction-pool.api    |
     ║                      |                                 ║    |         +------------------------------+      +----------------------------------+
     ║                      |                                 ║    |                                               
     ║          . . . . . . . . . . . . . . . . . . .         ║    |         +------------------------------+      +-----------------------------------+
     ║          .   mvno operator apis              .         ║    +-------▸ | operator-datastore.api       | ◂--- | operator-migration.api            |
     ║          .           |                       .         ║    |         +------------------------------+      +-----------------------------------+
     ║          .           |                       .         ║    |                                               
     ║          .           |                       .         ║    |         +------------------------------+      
 mvno-calls     .  +-----------------------------+  .         ║    +-------▸ | operator-cache.api           |      
 ----║--------▸ .  | operator-mvno.api           |  . --------║----+         | store: scripts, objects,etc. |      
 ◂---║--------- .  |                             |  .         ║    |         +------------------------------+
     ║          .  +-----------------------------+  .         ║    |                     
     ║          .           |                       .         ║    |         +------------------------------+
     ║          .           |                       .         ║    |         | operator-monitoring.api      |
 mvno-calls     .  +-----------------------------+  .         ║    |         +------------------------------+
 ----║--------▸ .  | operator-mvno.api.AbcTelecom|  . --------║----+                      
 ◂---║--------- .  |                             |  .         ║    |         +------------------------------+
     ║          .  +-----------------------------+  .         ║    +-------▸ | operator-grid.api            | // located in France
     ║          .           |                       .         ║    |         +------------------------------+
     ║          .           |                       .         ║    |                     |      ▼  ▲
 mvno-calls     .  +-----------------------------+  .         ║    |               +------------------------+
 ----║--------▸ .  | operator-mvno.api.DefTelecom|  . --------║----+               | operator-grid-node.api |   ◂--------▸  Mobile network core
 ◂---║--------- .  |                             |  .         ║    |               +------------------------+
     ║          .  +-----------------------------+  .         ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║          .                                   .         ║    |               +------------------------+
     ║          . . . . . . . . . . . . . . . . . . .         ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                      |                                 ║    |               +------------------------+
     ║                      |                                 ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                      |                                 ║    |               +------------------------+
     ║          . . . . . . . . . . . . . . . . . . .         ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║          .   mvno migration apis             .         ║    |               +------------------------+
     ║          .           |                       .         ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║          .           |                       .         ║    |               +------------------------+
     ║          .           |                       .         ║    |               | operator-grid-node.api |   ◂--------▸  Mobile network core
external-calls  . +-------------------------------+ .         ║    |               +------------------------+
-----║--------▸ . | operator-data-factory.api     | . --------║----+               | operator-grid-node.api |   ◂--------▸  Mobile network core
◂----║--------- . |                               | .         ║    |               +------------------------+
     ║          . +-------------------------------+ .         ║    |                     
     ║          .                                   .         ║    |
     ║          . . . . . . . . . . . . . . . . . . .         ║    |         +------------------------------+
     ║                                                        ║    +-------▸ | operator-grid.api            | // located in France (outside Europe)
     ║                                                        ║              +------------------------------+
     ║                                                        ║                          |      ▼  ▲
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+
     ║                                                        ║                    | operator-grid-node.api |   ◂--------▸  Mobile network core
     ║                                                        ║                    +------------------------+

~~~

The main idea it use to communicate using http between processes and keep implementation of each component simple and reduce common dependencies on microservice projects. 

# operator-service-registry.cli
Console application used for:
 * register/register public api
 * enabling/disabling mnvo.api
 * changing registry configuration
 * changing api config
 * querying the session
 * send a request to a mvno.api
 * getting logs
 * etc...

# operator-service-registry.api
Main entrance to authenticate external applications, it will redirected to the right public api. It used to discover api depending to it's api key. Public apis can be located any where. And it may possible to a partenair to retrieve the list of authorized endpoints.

# operator-mvno.api
Dedicated implementation for a mvno partenair as a web api that host the business logic.
Provide a better isolation, we can add new mvno-partenar without interruption
Mvno partenair make http calls to this api.
It can handle  N number of internal memory session instances. 
It expose commands and queries, only the needs not necessary all features.
All operator-mvno.api must used HttpAuthenticateHeader (and use the appropriate scheme, or a support a custom scheme that can be different to public api) and HttpAuthorizationHeader. It may be possible that the mvno.api will not get the endpoints of some.api like the operator-dispatch.api.
Theses services api will use their own DTO and expose business contracts.

# operator.administration.front
Represent a web front used by telecom operator staff for administration.
This front make http calls to internal web api, for:
 * configuration
 * viewing status
 * view logs
 * changing customers properties
 * add new customers
 * maintenance 
 * etc...

Mvno partenairs will not have access to it from mvno.api.

# operator-identity.api
Authenticate api and users, deliver permissions. Public api must authenticate to this api. It's a kind of directory, but it doesn't persist or managed business entities, only managed authentication, and system resources. Business entities are store on the datastore api. This api can have it's own persistence layer to save users, roles and permissions but never business entities.

This api provide also registration mecanism for apis. No external api, will be able to discovered internal/systems api through the operator-registry.api. This api must expose something to allow to retrieve the list of datastores ordered by a priority or something else that allow to discover the main datastore. An api can retrieve the list of datastore and move to the next datastore the current datastore is not available. Or it may be possible to introduce an api gateway that switch the datastore A to datastore B. The list will be enought for most cases.

# operator.cli
Console application used to control and build telecom infrastructure by making only http calls using command line. After a success full login, It can do the following tasks:
 * send command to the grid
 * making crud operations
 * query node status
 * getting logs
 * deactivate a grid-node
 * registerNode
 * changing node settings
 * Persist or remove an element the the operator global cache api
 * cancel a transaction
 * pause a transaction, even rollback a transaction (a transaction contains a list of steps and the step class will expose a method execute and a method call rollback, we can it forward for executing and moving backward on the collection and call the rollback methods)
 * import/export datastore contents
 * create SIM
 * create subscriber
 * deactivate SIM
 * setUserMobileBandwith
 * etc... 

In C#, the CLI can we be easy to write, you can use Microsoft System.CommandLine and use Gof Patterns (Command Pattern), or reuse somethinh similar from the CommandHandler used in CQRS (cqrs may not the recommended choice for a cli, but you can peek some idea from it) and make a series of http call inside a command object, and the command expose a validation method that throw exception in case of missing parameter, invalid parameters, and the execute method by the HttpClient with it's factory or consumme a service interface that make http calls internaly. 

~~~
 operator.cli.exe logon -u "admin" -p "password"
 operator.cli.exe grid create-node --id "1234465B-1888-48E8-BB43-181D2C1F682F" --type rabbit.telecom/1.1
 operator.cli.exe grid start-node --id "1234465B-1888-48E8-BB43-181D2C1F682F"
 operator.cli.exe network register-cellular --id "B8D531EB-18E8-47E5-B4B3-1D218C681FF2" 
 operator.cli.exe network enable-cellular --id "B8D531EB-18E8-47E5-B4B3-1D218C681FF2" --node 1234465B-1888-48E8-BB43-181D2C1F682F
 operator.cli.exe network set-cellular-bandwith --id "B8D531EB-18E8-47E5-B4B3-1D218C681FF2" --value 12345000 --node 1234465B-1888-48E8-BB43-181D2C1F682F
 operator.cli.exe network send-sms --id "B8D531EB-18E8-47E5-B4B3-1D218C681FF2" --value "Use Dirac equations"
 operator.cli.exe logout
~~~

a package repository is not present in the diagram. The cli must communicate with a hidden agent.api to install packages. There is also a different, the cli can communicate with the remote using SSH protocol to run scripts (like Ansible).

# operator-dispatcher.api
This api used to publish/subscribe to send and receive event for applications, it can expose the following event handling mecanisms:

 * send event to any application using http webhooks: sendevent method will used a http client and post a message, or enqueue a message
 * receive event using long pooling mecanism: by making http call on controller and pass a timeout value, the controller will block on concurrent queue until an event(s) as enqueue

the event must be persisted. This api must be used only to status changed, configuration changed. And never to send a action to the grid.api. the grid.api can be notified to changed. the mvno.api must never send a message to this api for sending or broacast an action to all grid.api. the mvno.api must get the list of grid.api and send or not a request to a grid.api.

it may be possible to introduce an operator-dispatcher.api reserved for publish/subscribe event messages to applications using webhook, etc... we can used Microsoft Signal-R for instance for publish/subscribe. 

the cli can expose messaging features, in this example if the target is not specified , we broadcast the message
~~~
 operator.cli.exe dispatcher send --target "B538ED1B-1478-8EE5-2183-1DCB4B68F21F" \
   --topic "event.bandwith.changed" \
   --message \
    {
        "node": "B8D531EB-18E8-47E5-B4B3-1D218C681FF2"
        "bandwith": "12345000",
    }
~~~

or it can be used to received messages:
~~~
 operator.cli.exe dispatcher subscribe --target "B538ED1B-1478-8EE5-2183-1DCB4B68F21F" --topic "event.sms.sended"
~~~
message received:
~~~
 "{
     "source": "B538ED1B-1478-8EE5-2183-1DCB4B68F21F",
     "message": "at the office anthony with blond hairs, harasses a colleague by throwing water in their face by using a spray, in the compagny entreprise general. it is not in the same team, it's harasse people and make violent criticims again him at the second day when he join the compagny just because it ask to some one to leave it's place because the zone is marked as reserved for his team... but this zone is shared with an another teams was not mentionned on panels only the name of his team"
  }"
~~~
# operator-datastore.api
One datastore per environnement DEV,PROD,etc... for failover and restoration and backup.
for sensitive data like credit card, the real value must be store on operator-vault.api which are not represent here. the CreditCardEntity can expose a kind of id-pointer to the vault or something similar.

About the entity persistance engine: use a sql database, or any database that support guid or uuid data type. some database doesn't support guid. guid must be prefered datatype reserved for entity aggregate root.

the cli can expose features

~~~
 operator.cli.exe datastore backup --file "my-backup.backup"
~~~

The datastore can use validation schemes that can be configured for making crud operations. And theses schemes can be managed by the operators staff from the administration.front app. the validator hanlder can browse properties on the target entity using reflection and select the right validator. The datastore must expose and adminstration controllers, for fetching and persist validation schemes.

# operator-migration.api

This api must expose method to run or cancel a migration and configure how the migration will be executed. For instance, a controller can expose a method to configure by passing migration settings, transformations settings, etc... For instance, when launching the migration, this api will read data on the cache-api and select memmory blocks id passed on the configuration settings. Then the migration will create/delete/udapte/transform entities on a parallel datastore.api not by using crud controllers, but instead to write by using a datastructure used by the audit trail. it make the migration api compatible to other datastore in case the system using multiple datastore. 

An example of the datastructure
~~~
   public sealed class AuditRecord
   {
         public Guid UniqueId { get; set; }
         public Guid? Previous { get; set; }
         public Guid? Next { get; set; }
         public DateTime TimeStamp { get; set; }
         public string? Operation { get; set; } 
         public Guid? SourceId { get; set; }
         public Guid SourceType { get; set; }
         public Guid EntityId { get; set; }
         public string? EntityType { get; set; }
         public string? ValueFormat { get; set; } // store the data format / serialization type info
         public string? OldValue { get; set; }
         public string? NewValue { get; set; }
   }
~~~

The second datastore.api reserved for migration. After the migration will complete, it pusblish a message to the dispatcher and a migration result status is saved on the datastore. From the operator-administration.api, people can view the migration result and decided to swap datastores by changing endpoints / or priority on datastore endpoint lists registered on the identity api. This api can also avoid duplicated commands send in case where a migration process migrate at runtime by reading block after block. So, at the end this api (or the transaction-pool.api recommanded) will build / or take MigrationTransactionEntity and launch on-event or on-demand.

For instance, we can have an operator-data-factory.api who write only on the operator-storage.api. And the migration.api will read only on the storage until all has been written.

running the migration with cli:
~~~
 operator.cli.exe datastore run-migration --target DATASTORE~1
~~~
or
~~~
 operator.cli.exe datastore run-migration --target DATASTORE[1]
~~~

Then change only the order and the datastore list and move the main datastore at the secondary level.
~~~
 operator.cli.exe datastore swap --from DATASTORE[1] --to DATASTORE[0]
~~~

and the migration api can also continue, the operator staff can send a request to add changes on the orignal datastore.

about migration, there is differents things to know before writing the migration api:
 * hard: read on the storage, write and ignore changes 
 * soft: read on the storage, write and add changes
 * fusion

The migration.api can consume migrations commands and used an audit trail to reconstruct the data and the relationships. The migration api will use a cursor that point to a particular position on the audit trail. Depending to the commands, the migration api, will apply transformation, and move forward or backward using the cursor. the audit trail can be looks like a linkedlist that store datastore operations with old, and new value. Using something similar to a linked list we fuse, detach, append, etc... and this approach can be use full where the primary datastore will be update during the migration. the migration api can decide, depending to the migration settings, to ignore change or to continue the migration with new audit trail operations records.
This api will used individual Command class (just a immutable POCO objects) and individual CommandHanlder<TCommand> classes that execute the datastore operation. For instance the first command could to clone previous element older that the cursor position and continue. the migration api settings can expose, the list of command, the cursor position, the validation schemes and other settings (storage api address, datastore endpoint, timeouts, etc... )

an exemple of migration settings:
~~~
   public sealed class MigrationConfiguration
   {
         public Endpoint SourceDatastore { get; set; }
         public Endpoint TargetDatastore { get; set; }
         public Endpoint DocumentUrl { get; set; } // the migration document (saved on the cache)
         public CursorConfiguration Cursor { get; set; }
         public Commands[] Commands { get; set; }
         public Transformation[] Transformations { get; set; } 
         public ValidationScheme[] ValidationSchemmes { get; set; }
   }
~~~

The migration api can also expose a controller for getting the realtime status where the operator staff can query the migration steps from the operator-administration.front 

# operator-transaction-pool.api
This api used to control a transaction by making:
 * start a transaction
 * stop a transaction
 * pause a transaction
 * execute step by step the next task of transaction
   
A transaction can be:
 * a class
 * a class load on different assembly
 * a script C#

This api will get an entity transaction from the datastore api. it will browse the task list call the execute or rollback method. Depending of the implementation of transaction-workflow, it can a be also class a script that make http call on web.api. It store the results/status/errors, etc... and the transaction can also implement retries mecanisms on the task execute method
The transaction must save it's status, that mark as restauration point in case of critical failure occurs. The after restart the api, we can restore the position of the transaction, and continue the process.

# operator-cache.api
It represent the global cache api. it can store any thing, and cache item can be persisted. 
In case of bulk commands, the storage store transactions including the status of each steps. Transaction represent the commands/workflow to execute. Each transaction store in the cache-api is just object with a id, a type, a list of step with status, and the transaction settings.
the cache-api can be used to store any kind of objects
structure

An example (the real implementation will be different, just to present some features)
~~~  
 public sealed class CacheElement
 {
     public Guid UniqueId { get; set; }
     public string Type { get; set; }
     public bool IsProtected { get; set; }
     public ulong? RetentionDays { get; set; }
     public long? SizeLimit { get; set; }
     public string Owner { get; set; }
     public Dictionary<string,string> Headers { get; set; }
     public Stream Content { get; set; }
 }

 public sealed class CacheElementOwner
 {
     public Guid UniqueId { get; set; }
     public string Type { get; set; }
     public HashSet<Guid> BlockIds { get; set; }
     public Dictionary<Guid ,HashSet<Guid> > Permissions { get; set; }
 }

~~~

the main challenge is about data modelisation, it could be nice that identity api will persiste resource object where the resource_id is the entity_id or it will contains a property for saving the entity id, or something different like uri this resource object will expose a permissions collection property or role identifier, or something else.

the cache-api must be controlled by permissions on create/remove/read/write/update.

The cli can expose features

~~~
  operator.cli.exe cache clear
~~~

# operator-data-factory.api
It's an example of an external system used to publish data, in this case it publish data migration and write on the cache-api.

# operator-grid.api
Used to managed node.api, route commands, etc... the grid api will send a command to a node will will be used a protocol translator / mobile core communication.
No MOM is used here: events driven are the requests sended by mvno.api or by the administration-front or from the cli.
This api must expose resgisterNode and unregisterNode
grid.api must have it'on entity stored into the datastore.
this api can be also to used to repeat command if no acknowledge has been received.

# operator-grid-node.api
Translate incomming commands to telecom infra and communication provide metrics.
this api can be also to used to repeat command if no acknowledge has been received.

# about security
All internal / public API will used TLS to secure communuication, the API key and custom Authentication Scheme can be implemented for internal communication. But it could be important to have probe like IDS, or even to write a WEB API that use raw socket to read incomming network traffic or embedded pcap-lib used by wireshark. It may important that to monitor bandwith where something like a fake network device like a switch that introduce delay and create customer unstatisfaction. An api gateway that include raw socket put before and after an api can be something usefull for the montoring-api. Maybe a distributed packet analysis could be nice, like a series of IDS api that form a kind distributed of wiresharked tool could be a nice tool to analysis realtime traffic at large scale.

# about load balancing
The monitoring service api will received or collect metrics from the api, and then it send updates to the operator-dispatcher.api. The message will contains the endpoint, a weigth (that represent a synthesis of the current overload) and a new factor called overloadProbability depending of allocation resources, etc.... These factors will influence the decision to to select a different api. And the monitoring service can send a request to an agent to build an new api to extends the system.

# about the failover
.

# Temp
Addinng a telecom.sdk used by the services apis ?
Add elastic search for telemetry ? do we need that ? with eventing.api we build stats.
fuse the operator-transaction-pool.api and operator-cache-api ?
 -> so no, we can have a data system that write a data for migration and let trigger a migration transaction that can be controlled step by step with a completion percentage. juste make clean seperation of concerns. the cache-api can be used by different api. 
the agent.api for deployment can use os containerization sdk ?

about downloading, write a poc for package manager, instead to send a request to a target agent, we send a request to a store, where the store will push to the agent/sink. and the client query download metrics by asking to the package store. just write a poc to see...

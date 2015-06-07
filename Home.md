Welcome to the cloudlet wiki!

Cloudlet server can be viewed as a software service that enables  cloulet clients(moblets) in mobile device to access cloudlet service run in secondary cloud (or node-E [edge Node]) behind core cloud but closer to mobile device.  Note cloudlet only maintains soft state , plus can connect and replicate with primary cloud application. This  offers latency optimized distributed service for multimedia interactive  applications such as  augmented reality, vehicular , wearable , face & speech recognition applications

The cloudlet project is an initiative to fast provision at node-E, a cloud based container Base-Image (or  B-Image VM or container) in front of a  public and private core cloud.  This is done with per-configured custom image build like an 8 MB qcow2 bootable disk image. Once this bootable image is available all one needs is the run-time memory image of coludlet application that needs to be inserted at a relative offset as  overlay with customizable chunks of binary delta images (δ-Image). This is just a synthesis of disk and ram images and thus i dependent of operating system linux or windows or Freebsd. This fast Cloudlet creation  helps move cloud application  closer to node at the Edge called node-E for low latency interactive and multi-media applications that are creating demand for future generation of human cognitive applications.


Glossary: 
coudlet - A VM or container based application run time made of boot-able base disk image of an OS called B-Image and Memory or RAM image of application instance called chunk of binary delta images (δ-Image).
moblet - A cloudlet agent or client running on mobile device also called moblet.
rapid previsioning of B-Image
node-E - This can be a wifi access point or a Node-B of UMTS or an eNode-B of LTE cellular access and associated Base station Tranceiver BTS where a compute cluster is available for cloudlet.
B-Image Bootable base Image of an OS in a standard disk format like AMI, QCOW2, ISO etc.


                                                                         +------------------+   
                                                                         | Core Cloud       |   
                                                    +-----------------+  | Application A    |   
                                                    |                 |  |                  |   
                                +                   |     Cloudelet A |  |                  |   
                  +-+ +---------+         +---------+Application      |  +----+-------------+   
           ++  ++               |         |         |                 |       |                 
          ++  +                 |         |         |  Soft State     +-------+ State Replicator
Antenna   |   + ++              |  +------++        +-------+---------+                         
+---------+--+  +--------+   +--+--+BTS    |                |  XX                               
|Mobile Phone|  |Cofee   +         +-------+                |   X                               
|Smart/Tablet++ |Shop/WiFi                         +--------+   XXX Cloudlet Motion             
|Cloudlet Cli|  +-----+--+                   +---+ |              XX                            
++ent(Moblet)|        |                      |CO +-+               XX                           
+------------+        |         +---------+  +-+-+ |                                            
                      +---------+WiFi     |    |   |           +----------------+               
                                |AP       +----+   |           |Fast Provisioned|               
                                +---------+        |           |Cloudlet A      |               
                                                   |           |Application     +               
                                                   +-----------+ B+Image + δ+Image              
                                  Node+E                       |                +               
                                                               +----------------+               




Figure 1. Showing Moblet (Cloudlet client A) chasing Application in Cloud A using Node-E at edge as the subscriber moves from one location to another(with different access like wifi,cellular etc.) by Cloudlet in Motion from closest Cloud at the edge fro Node-E.

This is achieved through 4 code base
1. A Moblet Agent (Cloudlet Client on Mobile Device)
2. A Cloudlet VM (container) running on nearest cloud Fast Provisioned using Base bootable OS image and runtime δ-Image as Mobile subscriber and device move from one to next location.
3. A Cloudlet Global register that allows Cloudlet Provider registration and shareable and interoperable with simlar offerings from other providers.
4. A replication mechanism between Cloud application and its soft-state little counterpart Cloudlet at Node-E.
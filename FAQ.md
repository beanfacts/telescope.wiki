# Frequently asked questions


***
Here are some of the most frequently asked questions.

1. **Q:** What is Telescope?  
   **A:** Telescope is a high performance Desktop streaming application using the RDMA protocol.

2. **Q:** How does Telescope work?  
   **A:** Telescope uses high performance NICs in order to facilitate high bandwidth transfers over RDMA. An RDMA transfer does a kernel bypass therefore the 
      CPU usage on the client is very very low

3. **Q:** What do I need to use Telescope?  
   **A:** You will need:
          1. 2 PCs running Linux (although the project should work with all distros, we have only tested with Debian based Distros)
          2. 2 RDMA Capable NIC that are compatible with each other (Make sure the NIC you buy use the same RoCE version as RoCE v1 does not work with 
             RoCE v2)

4. **Q:** Can I use telescope if I do not have a RDMA Capable NIC?  
   **A:** It is possible to run Telescope without using RDMA NICs by using SoftRoCE. However by using SoftRoCE the client will require higher specs due 
          to the over head of SoftRoCE.

5. **Q:** Can Telescope run on my windows machine?  
   **A:** No! Windows sucks. Currently it is not possible to run on a windows device due to how our display capture is implemented, however we do plan to 
      support windows in the future.  
6. **Q:** How much bandwidth do I actually need?  
   **A:** Telescope stream resolution is determined by your monitor resolution and refresh rate of your X display.
          By default, it streams at 24bpp without any chroma subsampling - For a 1080p/60Hz video stream, you will require approximately 3.1 Gbps of 
          available network throughput.  
          To calculate your bandwidth requirement, the formula is:  
          `BW (Mbps) = <width> * <height> * <bit depth> * <framerate> / 1048576`.
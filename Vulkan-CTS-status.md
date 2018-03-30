# Coverage status

| gfx-rs Backend | Total cases | Pass | Fail | Quality warning | Compatibility warning | Not supported | Resource error | Internal error | Timeout | Crash |
| -------------- | -- | -- | -- | - | - | - | - | - | - | - |
| *Vulkan* | 3576 | 652  | 676  | 0 | 0 | 2248 | 0 | 0 | 0 | 0 |
| *DX12* | 3563 | 1243 | 73  | 0 | 0 | 2247 | 0 | 0 | 0 | 0 |

Currently crashing on "dEQP-VK.api.object_management.single.buffer_view_uniform_r8g8b8a8_unorm".

# Hooking up CTS

Patch on Linux:
```diff
diff --git a/framework/platform/lnx/tcuLnxVulkanPlatform.cpp b/framework/platform/lnx/tcuLnxVulkanPlatform.cpp
index 02720f68..e96ccb08 100644
--- a/framework/platform/lnx/tcuLnxVulkanPlatform.cpp
+++ b/framework/platform/lnx/tcuLnxVulkanPlatform.cpp
@@ -180,7 +180,7 @@ class VulkanLibrary : public vk::Library
 {
 public:
        VulkanLibrary (void)
-               : m_library     ("libvulkan.so.1")
+               : m_library     ("libportability.so")
                , m_driver      (m_library)
        {
        }
diff --git a/framework/platform/surfaceless/tcuSurfacelessPlatform.cpp b/framework/platform/surfaceless/tcuSurfacelessPlatform.cpp
index f1fb2d51..85f4b371 100644
--- a/framework/platform/surfaceless/tcuSurfacelessPlatform.cpp
+++ b/framework/platform/surfaceless/tcuSurfacelessPlatform.cpp
@@ -89,7 +89,7 @@ class VulkanLibrary : public vk::Library
 {
 public:
        VulkanLibrary (void)
-               : m_library     ("libvulkan.so.1")
+               : m_library     ("libportability.so")
                , m_driver      (m_library)
        {
        }
```
Afterwards, follow the usual [build instructions](https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/README.md) of the CTS.

# Running CTS

Assuming both CTS and gfx-portability are built, one can run the suite with:
```
cd <builddir>/external/vulkancts/modules/vulkan
LD_LIBRARY_PATH=<portability>/target/debug/ ./deqp-vk --deqp-caselist-file=<vulkancts>/external/vulkancts/mustpass/1.0.2/vk-default.txt
```

View the results with:
```bash
cp <vulkancts>/doc/testlog-stylesheet/testlog.* .
python <vulkancts>/scripts/log/log_to_xml.py TestResults.qpa TestResults.xml
firefox TestResults.xml
```
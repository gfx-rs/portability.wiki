See our [README](https://github.com/gfx-rs/portability/blob/master/README.md) for the current CTS coverage status. Incoming PRs are expected to include the changes to the coverage, making it easy to track history.

# Hooking up CTS

## ICD

* On Windows, build with `--target i686-pc-windows-msvc` to match the platform of the CTS
* Set the `VK_ICD_FILENAMES` environment variable to the path of the [manifest](https://github.com/gfx-rs/portability/blob/master/libportability-icd/portability_debug.json).
* Override the [library path](https://github.com/gfx-rs/portability/blob/master/libportability-icd/portability_debug.json#L4) to the icd shared library.

## Static library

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
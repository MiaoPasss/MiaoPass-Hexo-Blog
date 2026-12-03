---
title: AssetBundle 与 Addressables
date: 2026-03-24 16:58:01
categories: 
- Game Engine
- Unity
tags:
- Resource Management
---

# AssetBundle
AssetBundle 本质是一个压缩的二进制文件，内部结构如下：

> AssetBundle 文件  
> ├── Header（包头：版本、压缩类型、元数据）  
> ├── Manifest（资源清单：资源名、依赖关系、GUID）  
> └── Data Segment（序列化的资源数据）  

支持两种压缩格式：
* LZMA：压缩率高，但加载时需整包解压，内存占用大
* LZ4：块压缩，按需解压，加载更快，推荐使用

## 依赖关系
AB 包之间存在依赖链，必须按顺序加载：

> bundle_character.ab  
> └── 依赖 bundle_texture.ab  
> └── 依赖 bundle_shader.ab  

如果 bundle_texture.ab 未加载，bundle_character.ab 中的资源会出现材质丢失（粉红色）。

## 关于 catalog.json

AB 是实际的数据包，可以包含：
* Prefab
* Texture、Sprite
* Scene
* Audio
* ScriptableObject
* 配置表
* 热更新 DLL 的 .bytes
* AOT 元数据 DLL 的 .bytes
* AB 是平台相关的，Android、iOS、Windows 通常需要分别构建。

*catalog.json* 不保存资源内容，它保存“资源怎样定位”的信息，例如：

> 地址/Label/GUID
> → 使用哪个 Provider
> → 对应哪个 AssetBundle
> → Bundle 的远端 URL
> → Bundle Hash、CRC、大小
> → 依赖哪些其他 Bundle
> → 最终加载的资源类型

所以运行时链路是：

> Addressables 地址  
> ↓ 查询  
> catalog.json  
> ↓ 找到 Bundle 地址和依赖  
> 下载/读取 AssetBundle  
> ↓  
> 从 AB 中取出 TextAsset、Prefab 等实际资源  

启用 Remote Catalog 后，启动流程通常是：
1. 加载 Player 内置的 Addressables 设置
2. 请求远端 catalog.hash
3. 与本地缓存 Hash 比较
4. Hash 不同则下载新的 catalog.json
5. 新 Catalog 指向新的或旧的 AB
6. 按需下载变化的 AB

带内容 Hash 的 AB 应当视为不可变文件，旧 AB 不要立即删除，因为新 Catalog仍可能引用未变化的旧 Bundle。

---

# Addressables
Addressables 是对 AssetBundle 的高层封装，核心组件：

> Addressables 系统  
> ├── Catalog（资源目录）  
> │     └── 地址(string) → 资源位置(本地/远程) 的映射表  
> ├── ResourceLocator（资源定位器）  
> │     └── 根据 Catalog 找到资源的实际路径  
> ├── ResourceProvider（资源提供者）  
> │     └── 负责实际的加载逻辑（本地文件/网络下载）  
> ├── AsyncOperationHandle（异步操作句柄）  
> │     └── 管理加载状态、进度、回调  
> └── ResourceManager（资源管理器）  
> └── 引用计数、内存管理  

## 加载流程

> `Addressables.LoadAssetAsync("Hero")`  
> ↓  
> ResourceLocator 查询 Catalog  
> ↓  
> 找到资源位置（本地 StreamingAssets 或远程 CDN URL）  
> ↓  
> ResourceProvider 加载对应的 AssetBundle  
> ↓  
> 自动加载所有依赖 Bundle  
> ↓  
> 从 Bundle 中提取目标资源  
> ↓  
> 引用计数 +1，返回 AsyncOperationHandle  

Addressables 内部维护引用计数，每次 LoadAssetAsync 计数 +1，每次 Release 计数 -1，归零时自动卸载 Bundle，这是它比原生 AB 包更安全的核心原因。

## 热更新检查（远程内容更新）
```cs
using System.Collections.Generic;
using UnityEngine.AddressableAssets.ResourceLocators;

public class AddressablesUpdater : MonoBehaviour
{
    IEnumerator Start()
    {
        // Step 1：检查 Catalog 是否有更新
        var checkHandle = Addressables.CheckForCatalogUpdates(autoReleaseHandle: false);
        yield return checkHandle;

        if (checkHandle.Status != AsyncOperationStatus.Succeeded)
        {
            Addressables.Release(checkHandle);
            yield break;
        }

        List<string> catalogsToUpdate = checkHandle.Result;
        Addressables.Release(checkHandle);

        if (catalogsToUpdate.Count == 0)
        {
            Debug.Log("无需更新");
            yield break;
        }

        // Step 2：更新 Catalog
        var updateHandle = Addressables.UpdateCatalogs(catalogsToUpdate, autoReleaseHandle: false);
        yield return updateHandle;

        List<IResourceLocator> updatedLocators = updateHandle.Result;
        Addressables.Release(updateHandle);

        // Step 3：下载更新的内容
        foreach (var locator in updatedLocators)
        {
            var sizeHandle = Addressables.GetDownloadSizeAsync(locator.Keys);
            yield return sizeHandle;

            long downloadSize = sizeHandle.Result;
            Addressables.Release(sizeHandle);

            if (downloadSize > 0)
            {
                Debug.Log($"需要下载: {downloadSize / 1024f / 1024f:F2} MB");

                var downloadHandle = Addressables.DownloadDependenciesAsync(locator.Keys);
                yield return downloadHandle;
                Addressables.Release(downloadHandle);
            }
        }

        Debug.Log("更新完成");
    }
}
```

## Create New Build
这里指 Addressables 的：

> Build  
> → New Build  
> → Default Build Script  

它构建的是 Addressables 内容，不等于构建 APK、AAB、IPA。New Build 的含义是“建立一个新的内容基线”：
* 根据当前 Group 和 Schema 重新生成 Catalog。
* 构建当前资源对应的 AssetBundle。
* 生成新的 addressables_content_state.bin。
* 不把某个已经发布的旧版本作为内容兼容约束。
* 可能利用本地构建缓存，但逻辑上仍然是新基线。

适合以下情况：
* 第一次发布。
* 发布新的 Player 大版本。
* 修改了 AOT 代码或原生插件。
* 升级 Unity、HybridCLR 或 Addressables。
* 修改 IL2CPP、裁剪、桥接代码。
* 大幅改变 Group、Bundle 布局、Build/Load Path。
* 原内容状态文件丢失或不可信。
* 更换平台。

每个正式 Player 基线都应该保存：

> Android / Player 1.0 / addressables_content_state.bin  
> iOS     / Player 1.0 / addressables_content_state.bin  

## Update a Previous Build
Update Build 获取已发布内容对应的addressables_content_state.bin，把它与当前资源状态比较，然后：
* 未变化的 Bundle 保持原名称和引用。
* 变化的 Bundle生成新版本。
* 生成新 Catalog。
* 新 Catalog 可以同时引用旧 Bundle 和新 Bundle。
* 它不会生成二进制差分补丁。
* Bundle 内只改了一个文件，也可能需要重新下载整个 Bundle。

例如初始版本：

> catalog v1:
> HotCode → hotcode_aaa.bundle
> Lobby   → lobby_111.bundle

只修改热更新 DLL 后：

> catalog v2:
> HotCode → hotcode_bbb.bundle   新 Bundle
> Lobby   → lobby_111.bundle     继续引用旧 Bundle

客户端只需要下载新 Catalog 和 hotcode_bbb.bundle。

Update Build 适合：
* 修改 HybridCLR 热更新 DLL。
* 修改远端 Prefab、图片、配置表。
* 修改活动和业务逻辑。
* 不需要修改 Player 原生/AOT 部分的内容更新。

## Addressables 和 Task
在 Unity 中，Addressables 负责异步加载资源，`Task` 让你用 `async/await` 等待加载结果。

```cs
AsyncOperationHandle<GameObject> handle = Addressables.LoadAssetAsync<GameObject>("Player");
```
`Addressables.LoadAssetAsync` 返回的是 `AsyncOperationHandle<T>`，它包含：
- Result：加载结果。
- Status：成功还是失败。
- Completed：完成时触发的回调。
- Task：供 await 等待的任务。

```cs
GameObject prefab = await handle.Task;
```
类似于协程，await 不会阻塞 Unity 主线程。 资源还没加载好时，当前方法暂停，Unity 继续执行后续帧；加载完成后，方法继续执行。

```cs 协程和Task代码实例
// 在协程中yield return
IEnumerator LoadPlayer()
{
    var handle = Addressables.LoadAssetAsync<GameObject>("Player");

    yield return handle;

    if (handle.Status == AsyncOperationStatus.Succeeded)
        Instantiate(handle.Result);

    // 保存 handle，在不再使用资源和实例时释放。
}

// 使用async/await
async Task LoadPlayerAsync()
{
    var handle = Addressables.LoadAssetAsync<GameObject>("Player");

    await handle.Task;

    if (handle.Status == AsyncOperationStatus.Succeeded)
        Instantiate(handle.Result);

    // 同样需要保存 handle，之后释放。
}
```

| 写法 | 方法内能否使用 `await` | 调用者能否 `await` | 异常如何处理 |
|---|---|---|---|
| `async Task SomeMethod()` | 可以 | 可以 | 异常记录在返回的 Task 中，调用者 `await` 时抛出 |
| `async void SomeMethod()` | 可以 | 不可以 | 异常交给同步上下文，调用者通常无法捕获 |
| `Task SomeMethod()` | 不可以直接使用 | 可以 | 直接抛出的异常在调用时捕获；返回 Task 的异常在 `await` 时捕获 |

等待完成之后，Addressables 的引用计数依然存在，需要在资源不再使用时调用：
```cs
Addressables.Release(handle);
```
如果通过普通 Instantiate 创建了实例，要保留资源句柄直到相关实例不再需要资源；如果使用 Addressables.InstantiateAsync，通常通过 Addressables.ReleaseInstance 释放实例。

`WaitForCompletion()` 则不同：它会同步等待、占住调用线程；`await handle.Task` 才是让出执行权、等待后继续。
# Unity-AsyncTask
async task in unity  similar to  Android AsyncTask

Build in Unity 5.3.4f

## 用法 Usage

```c#
AsyncTask task=AsyncTask.Create();

task.SetXXXX();

task.Excute();
```

## 方法 Method

**Create**:

创建一个异步任务实例

create an asynchronous task

**SetThreadMaxCount**:

设置线程池最大线程数

Set the maximum count of threads to thread pool

**SetDoInBackground**:

设置在子线程中执行的回调

Set the callback that executes on the child thread

**SetOnPostExecute**:

设置异步执行完成后的回调

Set the callback that executes completed on the child thread

**Excute**:

执行任务

execute the task

## License

[MIT + No Capture License (MITNC-1.1)](LICENSE.txt)

This license covers only original material owned by hcq0618 in this revision. Third-party material and other contributors’ work remain subject to their own terms. Previously granted licenses are unchanged.

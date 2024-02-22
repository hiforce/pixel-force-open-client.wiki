## 准备工作

打开ComfyUI，点击设置（见下图红框按钮）:

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/b73c8c99-4c57-4227-b9be-283ec277337d)

在弹出的界面中，把“启用开发者模式”选中，如下：

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/8773b6c9-8fd2-44d4-92fc-831275517c35)

在启用开发者模式周，管理面板上就会多出一个 “Save(API Format)”按钮。

在ComfyUI中，编辑好流程之后，可以依次点击 Save 以及 Save(API Format)按钮。会分别保存并下载 workflow.json和workflow-api.json。前者是您编辑好的流程的定义文件，而后者则是设置流程中用到的变量的数据文件。

## 启动ComfyUI流程的样例

样例代码地址：https://github.com/hiforce/pixel-force-open-client/blob/main/pixel-force-open-sample/src/main/java/hiforce/pixel/open/sample/general/GeneralPromptSample01.java

```java
public class GeneralPromptSample01 extends BaseSample {

    public static void main(String[] args) {
        GeneralPromptSample01 sample = new GeneralPromptSample01();
        sample.run();
    }

    @Override
    public void execute() throws Exception {
        ResourceResult result = getFirstAvailableResource();
        String resourceId = result.getResources().get(0).getId();

        String workflow = getTextFromResource("/general/01-default-workflow.json");
        String workflowApi = getTextFromResource("/general/01-default-workflow-api.json");
        GeneralPromptClientRequest request = new GeneralPromptClientRequest();
        request.setWorkflow(workflow);
        request.setWorkflowAPI(workflowApi);

        InvokeResult invokeResult = PixelForceClient.getInstance().generalPrompt(request);
        if (!invokeResult.getStatus().equals(ApiStatusEnum.SUCCESS.getCode())) {
            throw new RuntimeException("Failed to invoke General Prompt Workflow");
        }
        System.out.println("General Prompt invoke result:" + JSON.toJSONString(invokeResult));
        waitAndQueryTaskExecuteResult(invokeResult, resourceId);
    }
}
```

在样例代码中，会从resource中加载01-default-workflow.json测试流程文件，以及用于驱动该流程的数据文件01-default-workflow-api.json。在BaseSample基类中，您需要设置API调用所需要用到的Access Key以及Access Secret。关于如何获取Access Key以及Access Secret，可参考该视频：[https://www.youtube.com/watch?v=5bj3YOE-9vE&t=63s](https://www.youtube.com/watch?v=5bj3YOE-9vE&t=63s)

样例代码的流程图如下（就是默认流程）：

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/b8268bdc-1376-422e-b42b-9f73885a6c8a)

我们运行样例代码，可以看到如下输出：

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/66d8fa4f-b779-4a47-8679-9baaf96a5c14)

点击图片链接，可以看到生成的效果图：

![image](https://github.com/hiforce/pixel-force-open-client/assets/11450506/04fb9f21-5abe-4241-bb94-2e983c13410e)



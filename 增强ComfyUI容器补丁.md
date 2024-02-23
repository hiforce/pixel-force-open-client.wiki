打开ComfyUI安装目录下的server.py文件，在第125行 “@routes.get("/")” 上面，添加以下代码：
```python
        @routes.get("/queue_summary")
        async def get_queue_summary(request):
            queue_info = {}
            current_queue = self.prompt_queue.get_current_queue()

            running_queue = current_queue[0]
            running_ids = list()
            for queue in running_queue:
                prompt_id = queue[1]
                running_ids.append(prompt_id)
                running_info = {'prompt_id': prompt_id, 'current_node_id': self.last_node_id}
                queue_info['running_status'] = running_info

            pending_queue = current_queue[1]
            pending_ids = list()
            for queue in pending_queue:
                pending_ids.append(queue[1])

            queue_info['queue_running'] = running_ids
            queue_info['queue_pending'] = pending_ids
            return web.json_response(queue_info)


        @routes.get("/output/{prompt_id}")
        async def get_output_id(request):
            str = request.match_info.get("prompt_id", None)
            output = {}
            if str is None:
                return web.json_response(output)
            prompt_ids = str.split(",")
            for prompt_id in prompt_ids:
                the_result = self.prompt_queue.get_history(prompt_id=prompt_id)
                if len(the_result) == 0:
                    return web.json_response(output)

                result_info = {'outputs': the_result[prompt_id]['outputs']}
                output[prompt_id] = result_info

            return web.json_response(output)
```

这两个新增方法的目录是为了能查询当前任务的执行状态以及输出的文件信息。ComfyUI自己提供了 /queue、/history 等接口。但这些接口返回的数据量过大，不利于高并发情况下的最小数据交换的需求。因此，pixel-force-open-client需要您在使用本客户端对自行构建的ComfyUI容器进行集成调用时，请确保本补丁已经完成安装。
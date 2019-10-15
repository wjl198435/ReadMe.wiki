## 1. home assistant 定时任务实现方法:
    1.asyncio.sleep(interval)
    2. async with async_timeout.timeout(10):
        source = await camera.stream_source()
    3.hass.helpers.event.async_track_time_interval(update_tokens, TOKEN_CHANGE_INTERVAL)

### 2.参考用法:
    /Users/wangjinliang/Work/HomeAssistant/home-assistant/homeassistant/components/camera/__init__.py


### 3.异步任务实现:
```
    def turn_off(self):
       """Turn off camera."""
        raise NotImplementedError()

    @callback
    def async_turn_off(self):
        """Turn off camera."""
        return self.hass.async_add_job(self.turn_off)
```

### 4.异步执行:
    await hass.async_add_executor_job(_write_image, snapshot_file, image)

<!-- 接口文档 父页面-->
<template>
  <div class="app-container">88888
    <iframe
      src="http://localhost:15000/#/foreign-trade/online-order?a='aaa'&b='bbb'"
      width="100%"
      height="100%"
      frameborder="0"
      ref="iframeParent"
      @load="onloadIframe"
    ></iframe>
    <!-- src="https://www.apifox.cn/apidoc/shared-195e783f-4d85-4235-a038-eec696de4ea5" -->
  </div>
</template>

<script setup lang="ts">
import { onMounted, getCurrentInstance, nextTick } from 'vue';
// import type { ComponentInternalInstance } from "vue";

onMounted(() => {
  console.log("wwww")
  // window.addEventListener("message", (e) => {
  //   console.log("event", e);
  // })
  // thisInstance.ctx.$refs.iframeParent.onload = ()=>{
  //   console.log('页面已经加载完毕了')
  //   // thisInstance.ctx.$refs.iframeParent.contentWindow.postMessage({type: "actions", data: "5555"}, "*");
  //   setTimeout(()=>{
  //     thisInstance.ctx.$refs.iframeParent.contentWindow.postMessage({type: "actions", data: "5555"}, "*");
  //   },5000)
  // }
})
const thisInstance = getCurrentInstance() as any;
const onloadIframe = () => {
  // nextTick(() => { // 你要在子页面加载完成之后在发送消息， 如果在子页面之前发送消息的话，子页面就没有来得及监听，消息就已经出去了，我查查如何监听子页面监听完毕
  //   console.log('消息已经送')
    setTimeout(()=>{
      thisInstance.ctx.$refs.iframeParent.contentWindow.postMessage({type: "actions", data: "5555"}, "*");
    },5000)
  //   thisInstance.ctx.$refs.iframeParent.contentWindow.postMessage({type: "actions", data: "5555"}, "*");
  // });
  // thisInstance.ctx.$refs.iframeParent.onload = ()=>{
  //   thisInstance.ctx.$refs.iframeParent.contentWindow.postMessage({type: "actions", data: "5555"}, "*");
  // }
};

</script>

<style lang="scss" scoped>
/** 关闭tag标签  */
.app-container {
  /* 50px = navbar = 50px */
  height: calc(100vh - 50px);
}

/** 开启tag标签  */
.hasTagsView {
  .app-container {
    /* 84px = navbar + tags-view = 50px + 34px */
    height: calc(100vh - 84px);
  }
}
</style>

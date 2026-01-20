<template>
  <div id="ViewQuestionView">
    <a-row :gutter="[24, 24]">
      <a-col :md="8" :xs="24">
        <a-tabs default-active-key="question">
          <a-tab-pane
            key="question"
            title="题目"
            style="height: 70vh; overflow: auto"
          >
            <a-card v-if="question" :title="question.title">
              <a-descriptions title="运行限制">
                <a-descriptions-item label="时间限制">
                  {{ question.judgeConfig.timeLimit ?? null }} ms
                </a-descriptions-item>
                <a-descriptions-item label="内存限制">
                  {{ question.judgeConfig.memoryLimit ?? null }} MB
                </a-descriptions-item>
              </a-descriptions>
              <MdViewer :value="question.content || ''" />

              <template #extra>
                <a-space wrap>
                  <a-tag
                    v-for="(tag, index) of question.tags"
                    :key="index"
                    color="blue"
                  >
                    {{ tag }}
                  </a-tag>
                </a-space>
              </template>
            </a-card>
          </a-tab-pane>
          <a-tab-pane key="comment" title="评论" disabled> </a-tab-pane>
          <a-tab-pane key="answer" title="答案">
            <div style="text-align: center; width: 100%; margin-top: 120px">
              <a-tooltip mini content="欸嘿" position="bottom">
                <span>成为大会员查看答案</span>
              </a-tooltip>
            </div>
            {{ (question && question.answer) || "" }}
          </a-tab-pane>
        </a-tabs>
      </a-col>
      <a-col :md="16">
        <a-form :model="form" layout="inline">
          <a-form-item field="title" label="编程语言" style="min-width: 240px">
            <a-select v-model="form.language" :style="{ width: '100%' }">
              <a-option disabled>cpp</a-option>
              <a-option>java</a-option>
              <a-option disabled>go</a-option>
            </a-select>
          </a-form-item>
        </a-form>
        <CodeEditor
          :code="form.code as string"
          :language="form.language"
          :handle-change="changeCode"
        />
        <a-divider size="0" />
        <a-button type="primary" style="width: 120px" @click="doSubmit">
          提交检测
        </a-button>
      </a-col>
    </a-row>
  </div>
</template>

<script setup lang="ts">
import { onMounted, ref, withDefaults, defineProps } from "vue";
import message from "@arco-design/web-vue/es/message";
import CodeEditor from "@/components/CodeEditor.vue";
import MdViewer from "@/components/MdViewer.vue";
import {
  QuestionControllerService,
  QuestionSubmitAddRequest,
  QuestionVO,
} from "../../../generated";

interface Props {
  id: string;
}

const props = withDefaults(defineProps<Props>(), {
  id: () => "",
});

const question = ref<QuestionVO>();

const loadData = async () => {
  const res = await QuestionControllerService.getQuestionVoByIdUsingGet(
    props.id as any
  );
  if (res.code === 0) {
    question.value = res.data;
  } else {
    message.error("获取数据失败，" + res.message);
  }
};

const form = ref<QuestionSubmitAddRequest>({
  language: "java",
  code: "",
});

/**
 * 提交代码
 */
const doSubmit = async () => {
  if (!question.value?.id) {
    return;
  }
  const res = await QuestionControllerService.doQuestionSubmitUsingPost({
    ...form.value,
    questionId: question.value.id,
  });
  if (res.code === 0) {
    message.success("提交成功");
  } else {
    message.error("提交失败，" + res.message);
  }
};

/**
 * 页面加载时请求数据
 */
onMounted(() => {
  loadData();
});

const changeCode = (value: string) => {
  form.value.code = value;
};
</script>

<style>
#ViewQuestionView {
  max-width: 1600px;
  margin: 0 auto;
}
#ViewQuestionView .arco-space-horizontal .arco-space-item {
  margin-bottom: 0 !important;
}
</style>

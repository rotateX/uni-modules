<template>
	<view class="content">
		<hb-barrage-scroll :barrageList="dataList" :barrageScrollSpeed="2" :barrageItemHeight="50" :showAreaCount="5" :barrageItemStyle="barrageItemStyle" />
	</view>
</template>

<script>
export default {
	data() {
		return {
			title: 'Hello',
			dataList: [
				{
					id: 0,
					content: '效果好极了！'
				},
				{
					id: 1,
					content: '一般 '
				},
				{
					id: 2,
					content: '发货快 质量不错'
				},
				{
					id: 3,
					content: '发货快'
				},
				{
					id: 10,
					content: '效果好极了！'
				},
				{
					id: 11,
					content: '一般 '
				},
				{
					id: 12,
					content: '发货快 质量不错'
				},
				{
					id: 13,
					content: '发货快'
				},
			],
			barrageItemStyle: {
				fontSize: '24rpx',
				background: 'rgba(255,192,203, 0.2)',
				color: 'rgb(255,192,203)',
				border: '2rpx solid #FFC0CB'
			}
		}
	},
	onLoad() {

	},
	methods: {

	}
}
</script>

<style>
.content {
	margin-top: 200rpx;
	height: 500rpx;
	box-sizing: border-box;
	padding: 20rpx;
}
</style>

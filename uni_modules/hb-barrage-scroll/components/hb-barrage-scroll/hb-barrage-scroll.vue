<template>
	<view class="barrage-scroll-container" v-if="barrageList && barrageList.length > 0" :style="{ height: `${ showAreaCount * barrageItemHeight }rpx` }">
		<!-- 内层滚动容器 -->
		<view 
			class="barrage-scroll-wrapper"
			:style="{ 
				transform: `translateY(${barrageScrollY}rpx)`
			}"
		>
			<view 
				class="barrage-item" 
				v-for="item in barrageList" 
				:key="item.id"
				:style="{ height: `${barrageItemHeight}rpx`, ...barrageItemStyle }"
			>
				{{ truncateText(item.content || '', 16) }}
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		name: 'HbBarrageScroll',
		props: {
			/**
			 * 评论数据数组
			 * @type {Array}
			 * @description 用于滚动显示的评论列表，每个评论项需要包含 id 和 content 属性
			 * @example
			 * [
			 *   { id: 0, content: '效果好极了！' },
			 *   { id: 1, content: '发货快 质量不错' }
			 * ]
			 * @property {string|number} id - 评论项的唯一标识，用于 v-for 的 key
			 * @property {string} content - 评论显示的文本内容，如果为空则显示空字符串
			 */
			barrageList: {
				type: Array,
				default: () => []
			},
			barrageScrollSpeed: {
				type: Number,
				default: 1.5
			},
			barrageItemHeight: {
				type: Number,
				default: 50
			},
			// 展示区域条数
			showAreaCount: {
				type: Number,
				default: 3
			},
			// 滚动标签样式
			barrageItemStyle: {
				type: Object,
				default: () => {},
			},
		},
		data() {
			return {
				barrageScrollTimer: null, // 评论滚动定时器
				barrageScrollY: 0, // 内层容器的滚动位置（translateY）
			};
		},
		watch: {
			barrageList: {
				handler(newVal) {
					if (newVal && newVal.length > 0) {
						this.initBarrage();
					} else {
						this.clearBarrageTimers();
					}
				},
				immediate: true
			}
		},
		beforeDestroy() {
			// 组件销毁前清理定时器
			this.clearBarrageTimers();
		},
		methods: {
			// 初始化评论
			initBarrage() {
				if (!this.barrageList || this.barrageList.length === 0) {
					return;
				}
				
				// 清理之前的定时器
				this.clearBarrageTimers();
				
				// 初始化滚动位置 处于外部容器底部
				this.barrageScrollY = this.showAreaCount * this.barrageItemHeight;
				
				// 启动持续滚动动画
				this.startBarrageScroll();
			},
			
			// 启动评论滚动动画（持续滚动内层容器，循环播放）
			startBarrageScroll() {
                this.barrageScrollTimer = setInterval(() => {
                    const totalHeight = this.barrageList.length * this.barrageItemHeight;

					this.barrageScrollY -= this.barrageScrollSpeed;
					
					if (Math.abs(this.barrageScrollY) >= totalHeight) {
						this.barrageScrollY = this.showAreaCount * this.barrageItemHeight;
					}
				}, 33); //  约30fps 
			},
			
			// 清理评论定时器
			clearBarrageTimers() {
				if (this.barrageScrollTimer) {
					clearInterval(this.barrageScrollTimer);
					this.barrageScrollTimer = null;
				}
			},
			
			// 截断文本
			truncateText(text, maxLength) {
				if (!text) return '';
				if (text.length <= maxLength) return text;
				return text.substring(0, maxLength) + '...';
			}
		}
	}
</script>

<style scoped lang="scss">
	/* 评论容器 - 外层容器 */
	.barrage-scroll-container {
		position: absolute;
		left: 0rpx;
		width: 750rpx;
		height: 150rpx;
		overflow: hidden; /* 超出部分隐藏 */
		pointer-events: none;
		/* 顶部渐变遮罩效果 */
		-webkit-mask-image: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,1) 15%, rgba(0,0,0,1) 100%);
		mask-image: linear-gradient(to bottom, transparent 0%, rgba(0,0,0,1) 15%, rgba(0,0,0,1) 100%);
		box-sizing: border-box;
	}
	
	/* 内层滚动容器 */
	.barrage-scroll-wrapper {
		position: relative;
		width: 100%;
		will-change: transform;
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		box-sizing: border-box;
		gap: 16rpx;
	}
	
	/* 评论项 */
	.barrage-item {
		box-sizing: border-box;
		position: relative;
		left: 0;
		padding: 8rpx 16rpx;
		background: rgba(35,183,204, 0.2);
		border-radius: 20rpx;
		font-size: 24rpx;
		color: rgb(35, 183, 204);
		white-space: nowrap;
		overflow: hidden;
		text-overflow: ellipsis;
		max-width: 480rpx;
		line-height: 1.6;
		backdrop-filter: blur(10rpx); /* 毛玻璃效果 */
		-webkit-backdrop-filter: blur(10rpx);
		word-break: keep-all;
		border: 1px solid darkcyan;
		display: flex;
		align-items: center;
	}
</style>


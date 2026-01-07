<template>
	<view style="padding-top: 100rpx;">
		<div style="text-align: center;font-size: 30px;margin-bottom: 20px;">吃什么嘞？</div>
		<div class="card" v-if="curItem.text">
			<div>{{curItem.text}}</div>

			<image style="width: 100px;height: 100px;margin-top: 10px;
" v-if="curItem.imgs&&curItem.imgs.length" :src="curItem.imgs[0].src" mode="aspectFill"></image>
		</div>

		<LuckyWheel ref="myLucky" width="700rpx" height="700rpx" :blocks="blocks" :prizes="prizes" :buttons="buttons"
			:defaultStyle="defaultStyle" @start="startCallBack" @end="endCallBack" />
	</view>
</template>

<script>
	import LuckyWheel from '/components/@lucky-canvas/uni/lucky-wheel.vue'
	let count = 0
	let step = 0

	const totalSteps = 40 // 总步数（越大转得越久）
	const minDelay = 30 // 最快速度（ms）
	const maxDelay = 200 // 最慢速度（ms）
	export default {
		components: {
			LuckyWheel
		},
		data() {
			return {
				blocks: [{
					padding: '6px',
					background: '#E22C2C',
					// imgs: [{
					// 	src: '/static/logo.png',
					// 	width: '100%',
					// 	height: '100%'
					// }]
				}],
				prizes: [],
				curItem: {},
				buttons: [{
						radius: '50px',
						background: '#FEC9B0'
					},
					{
						radius: '45px',
						background: '#E22C2C'
					},
					{
						radius: '40px',
						background: '#F9D84A',
						pointer: true,
						// imgs: [{
						// 	src: '/static/logo.png',
						// 	width: '100%',
						// 	height: '100%',
						// 	top: '0px',
						// }],
						fonts: [{
							text: '开始',
							top: '-10px',
							fontSize: '25px'
						}]
					},
				],
			}
		},
		created() {
			const list = [{
				text: '肯基基',
				img: '/static/肯德基.jpg'
			}, {
				text: '麦当当',
				img: '/static/麦当劳.jpg'
			}, {
				text: '螺蛳粉',
				img: '/static/螺蛳粉.jpg'
			}, {
				text: '猪杂粉',
				img: '/static/螺蛳粉.jpg'
			}, {
				text: '南昌拌粉',
				img: '/static/螺蛳粉.jpg'
			}, {
				text: '肉饼汤',
				img: '/static/肉饼汤.jpg'
			}, {
				text: '糖水',
				img: '/static/糖水.jpg'
			}, {
				text: '麻辣烫',
				img: '/static/麻辣烫.jpg'
			}, {
				text: '曹氏鸭脖',
				img: '/static/炒饭.jpg'
			}, {
				text: '薯条',
				img: '/static/虾条.jpg'
			}, {
				text: '烧鸭粉',
				img: '/static/云南米线.jpg'
			}, {
				text: '小酥肉',
				img: '/static/小酥肉.jpg'
			}, {
				text: '肉夹馍',
				img: '/static/肉夹馍.jpg'
			}, {
				text: '云南米线',
				img: '/static/云南米线.jpg'
			}, {
				text: '烧鸭腿',
				img: '/static/煲仔饭.jpg'
			}, {
				text: '粥',
				img: '/static/海鲜粥.jpg'
			}]
			const renderList = list.slice().reverse()

			for (let i = 0; i < renderList.length; i++) {
				const item = renderList[i]

				if (item.img) {
					item.imgs = [{
						src: item.img || '',
						width: '35px',
						height: '35px',
						top: '3%'
					}]
				}


				item.fonts = [{
					text: item.text,
					top: '35%'
				}]

				item.background = i % 2 === 0 ?
					'#e9e8fe' :
					'#b8c5f2'
			}

			this.prizes = list
		},
		methods: {
			run() {
				if (this.isScuess) {
					return
				}
				// 缓动比例 0 ~ 1
				const progress = step / totalSteps

				// easeInOut 缓动函数
				const ease =
					progress < 0.5 ?
					2 * progress * progress :
					1 - Math.pow(-2 * progress + 2, 2) / 2

				// 当前延迟（先慢 → 快 → 慢）
				const delay = maxDelay - ease * (maxDelay - minDelay)

				// 切换高亮项
				this.curItem = this.prizes[count]
				count = (count + 1) % this.prizes.length

				step++

				if (step <= totalSteps) {
					setTimeout(this.run, delay)
				}
			},
			// 点击抽奖按钮触发回调
			startCallBack() {
				if (this.isStartCallBack) return
				this.isScuess = false
				this.isStartCallBack = true
				count = 0
				step = 0
				// 先开始旋转
				this.$refs.myLucky.play()
				this.run()

				// 使用定时器来模拟请求接口
				setTimeout(() => {
					// 假设后端返回的中奖索引是0
					const index = Math.floor(Math.random() * this.prizes.length)
					// 调用stop停止旋转并传递中奖索引
					this.$refs.myLucky.stop(index)

					setTimeout(() => {
						this.isScuess = true
						this.isStartCallBack = false
						this.curItem = this.prizes[index]
					}, 2000)

				}, 3000)
			},
			// 抽奖结束触发回调
			endCallBack(prize) {
				// 奖品详情
				console.log(prize)
			}
		}
	}
</script>

<style>
	.card {
		flex-direction: column;
		width: 50%;
		margin: 0 auto;
		margin-bottom: 20px;
		display: flex;
		align-items: center;
		/* 垂直居中 */
		justify-content: center;
		/* 水平居中 */
		font-size: 25px;
		background: linear-gradient(135deg, #e9e8fe, #b8c5f2);
		border-radius: 16px;
		padding: 24px;
		box-shadow: 0 6px 18px rgba(97, 125, 242, 0.25);
	}
</style>
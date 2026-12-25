在线验证演示视频目录
====================

请将演示视频（mp4 或 webm 格式）放入本目录，文件名需与 index.html 中
演示组件配置区（CORRECT_FILE / VIDEOS 数组）一致：

  demo-user.mp4        注册用户本人朗读挑战语的真实样本 —— 唯一可通过验证的视频
  impersonator.mp4     未注册用户冒充（自然人冒充攻击）       —— 验证拒绝
  faceswap-fake.mp4    FaceSwap 换脸伪造攻击                  —— 验证拒绝
  wav2lip-fake.mp4     Wav2Lip 唇同步伪造攻击                 —— 验证拒绝

说明：
1. 演示为纯前端模拟，判定规则：仅当所选/所上传视频文件名等于 demo-user.mp4 时通过。
2. 视频文件尚未放入时，演示页对应卡片会显示"视频待补充"占位，不影响页面其余部分。
3. 若要更换"正确视频"，只需修改 index.html 中演示组件的 CORRECT_FILE 与
   VIDEOS 配置（搜索 "CORRECT_FILE" 即可定位）。
4. 建议视频分辨率 640x480 左右、时长 5-15 秒，控制文件大小（GitHub Pages 单文件上限 100MB）。

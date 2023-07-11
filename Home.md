Welcome to the PMSM-Inverter-Design-PCB wiki!
# PMSM-Inverter-Design-PCB 
<p>Documenting the progress of an attempt to design an inverter for a permanent magnet synchronous motor (three-phase).<br>
记录尝试设计永磁同步电机（三相）的逆变器的进展，希望能成功！（写的很乱，中英混杂，最后再整理吧）<br>
走过路过，给个星星支持一下吧~</p>
<hr>

# Content目录
<ul>
  <li><a href="#1背景知识">1背景知识</a> </li>
    <ul>
      <li><a href="#11永磁同步电机的基本结构">11永磁同步电机的基本结构</a></li>
      <li><a href="#12几种常见坐标系-ABC-ɑβ-dq">12几种常见坐标系 ABC ɑβ dq</a></li>
      <li><a href="#13几种常见的控制方法-VVVF-FOC-DTC">13几种常见的控制方法 VVVF FOC DTC</a></li>
      <li><a href="#14空间脉宽调制技术-SVPWM">14空间脉宽调制技术 SVPWM</a></li>
    </ul>
  <li><a href="#2使用的软件">2使用的软件</a></li>
    <ul>
      <li><a href="#21Altium-Designer">21Altium Designer</a></li>
      <li><a href="#22Code-Composer-Studio">22Code Composer Studio</a></li>
    </ul>
  <li><a href="#3逆变器DSP控制部分">3逆变器DSP控制部分</a></li>
    <ul>
      <li><a href="#31PWM信号驱动电路">31PWM信号驱动电路</a></li>
      <li><a href="#32检测电路">32检测电路</a></li>
      <li><a href="#33保护电路">33保护电路</a></li>
      <li><a href="#34电源">34电源</a></li>
    </ul>
  <li><a href="#4原理图绘制">4原理图绘制</a></li>
  <li><a href="#Reference">Reference</a></li>
</ul>
<hr>

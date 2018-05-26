###  the key characteristics of UML, 
that is, the rich set of diagram types and the freedom with which the designer can model a system
丰富的图表类型以及设计者可以对系统进行建模的自由度

# 摘要
本文提出了一种新的技术来正式验证通过一组异构UML图捕获的实时系统模型。 该技术基于以下关键要素：
1. UML图的一个子集，称为C-UML，它允许设计者通过几种图来描述系统的组件和它们的行为（例如状态机图，序列 图表，活动图，交互概览图）以及从UML MARTE配置文件中获取的原型; 
1. 通过度量时间逻辑TRIO的公式定义的C-UML图的形式语义; 
1. 一种称为Corretto的工具，它实现了前述的语义，并允许用户在建模系统上执行正式的验证任务。 我们通过一系列来自学术和工业领域的不同案例研究来验证我们方法的可行性。

# C-UML (Corretto UML)
* 整合大量图表类型到单一连贯框架中
* C-UML提出了一个全面的框架，可以适应类，对象，状态机，活动，序列和交互概述图。 C-UML通过在不同图表类型之间共享的适当事件集合来关注不同图表之间的相互依赖关系。 另外，它借鉴了MARTE（UML实时和嵌入式系统的建模和分析简介）中的时间概念，这使得它特别适用于定时系统的规范，其正确性取决于它们确保关于他们的活动和事件的关系的能力。 Corretto Property Language（CPL）允许用户以面向OCL的方式陈述系统验证的属性
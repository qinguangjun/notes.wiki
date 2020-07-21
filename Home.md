# <div align='center' ><font size='50'>机器学习中的安全与隐私</font></div>

原著：David Evans, 2018.5.6

URL: https://secml.github.io

翻译：秦广军，北京联合大学，zhtguangjun@buu.edu.cn, qingj@buaa.edu.cn

2020.7.19

------

[TOC]



-----

## 说明

本文是佛吉尼亚大学2018年春季研究生课程的相关材料，重点是理解机器学习系统中的风险对抗，以及怎样设计更鲁棒的机器学习系统来迁移这些风险。

该课程面向有志向的本科生（经教师许可），以及对对抗性机器学习、隐私保护机器学习、机器学习的公平性和透明度，以及其他相关主题感兴趣的研究生。如果有机器学习和安全背景最好，但是只要您愿意并且能够自学一些基础材料，这些背景也不是完全需要。

----

## 第一课：对抗机器学习概述

26 Jan, 2018· by Team Panda    

### 机器学习背景

在监督机器学习中，用带有标签的数据来训练模型，从样本中抽取特征，用算法来训练模型，在输入和输出（标签）之间建立关系。

为了分类测试数据，分类器采用决策边界来区分数据属于哪一类。在两类别统计分类问题中，决策边界会将所有向量空间分割为两个分离的类别，SVM就是一种典型的线性分类器，它试图寻找一条边界将两个邻近点分类为不同类别，也就是寻找一条线，这两个点到这条线等距。

### 损失函数

损失函数定义了给定模型在特定场景下预测结果的好坏程度，可以用曲线及其梯度来描述。该曲线的变化指明需要采用什么样合适的方法来更新参数，以使得模型在预测时更加精确。常见的损失函数是“0-1损失函数”：
$$
L(\hat{y},y)=I(\hat{y}\neq y)
$$
其中，$I$是指示函数。Hinge-Loss损失函数也比较常用，它在0-1指示函数上提供了一个相对紧致的凸上界。 

### 梯度下降

梯度下降是用于最小化成本函数的一种最优化算法，它沿着下降最快的方向逐代移动。在机器学习里，我们一般用梯度下降来更新模型的参数（线性回归的系数，神经网络的权重等）。

![gradient_descent_graph](/home/qgj/work/note/SECML/gradient_descent_graph.png)

**图片来源：https://sebastianraschka.com/faq/docs/closed-form-vs-gd.html**

图中，权重从初始值开始慢慢下降，$J_{min}$是成本函数的最小值，可以通过解最优化算法来获得。

最近几年，DNN在信息处理领域获得成功的应用，诸如计算机视觉、语音识别等。但是，DNA（deep neural architectures）也像其他机器学习算法一样，容易受到攻击，也就是所说的对抗样本。这些系统可以被刻意的操作所愚弄，通过修改真实样本让模型相信这个被修改的样本能够以高置信度被分类正确类别。为了防御此类对抗攻击，研究人员在许多方向上进行了探索，包括数据增强、增加模型复杂度、重训练、预处理等，主要目的是保护模型，对抗攻击者的对抗操作。

### 应用与漏洞

为了更好的理解机器学习中安全与隐私的意义，后续内容将给给出一些应用案例，并考察可能的攻击后果。

最常见的应用之一就是自动驾驶，它大量使用用机器学习算法来进行图像识别，诸如识别交通信号、道路风险等任务。如果攻击者能够误导分类，比如让限速信号识别为停止信号，在交叉路口忽略行人，这将导致财产和人身处于危险之中。但幸运的是，自动驾驶也使用了许多不同的技术来避免发生此类事故，比如电子地图、LIDAR等，这使得汽车可以一定程度上避免受误分类的直接攻击。

在医疗领域，也经常会看到机器学习的使用，可以从病人的历史数据中识别某种模式和趋势，以用于辅助诊断，识别医学图像中的异常现象，甚至评估医院工作效率。在医疗卫生领域使用机器学习算法，产生了新的问题，病人数据怎样被用于有益的目的，比如预测用药剂量，但是却不冒犯病人的个人隐私。

ML的应用举不甚举，诸如广告推荐、诈骗检测、恶意软件检测等等，每种应用都存在安全或隐私问题需要考虑。

### 对抗样本

在机器学习中，对抗样本指被可以修改的输入，使得模型返回不同的、错误的输出。经典的对抗样本案例来自Goodfellow 等人发表的论文，他们在一张熊猫图片上精心增加噪音，从而导致分类误判，分类器误判为长臂猿，但是人眼看到的还是一张熊猫图片。

![panda](panda.png)

**图片来源：https://arxiv.org/pdf/1412.6572.pdf**

在Biggio等人对AML的综述论文中提到，AE首次描述是在2004年的垃圾邮件过滤器中，Dalvi等人，以及Lowd和Meek发现，稍微修改垃圾邮件，就能使它们通过过滤器的检查，而不损失任何信息。在次之后，该研究领域慢慢扩展到了其他应用领域，比如基于机器徐熙的图像和恶意软件识别。随着DL技术在目标识别方面的应用量的增加，2014年左右，当Szegedy等人发现DCN也容易受AE攻击时，AE的研究迅速扩张。从那时开始，该领域的研究持续增加，出现了越来越多的论文。

### 攻击方法分类

攻击依据多种特有多种分类方法，通常按攻击方法、攻击目标、对抗者对目标了解的知识水平等，可参看Papernot等人的论文。

#### 攻击方法

下毒攻击（posioning attack, PA），指对抗者把刻意修改的样本添加到训练数据中，从而干扰学习过程，并操纵最后的训练模型。逃逸攻击(evasion attack ,EA)，指修改可正确分类的样本，再送回分类器，使得分类结果误判。这两种攻击方法的关键区别是，发生在ML工作流程的不同阶段，PA发生在训练之前，而EA发生在训练之后的测试阶段。

![ml_pipeline](ml_pipeline.jpg)

**图片来源：https://docs.google.com/presentation/d/1dFRjRfCIz1TChZYfIY_FLYiSk7nNmdBY2luJ8T_TCAE/edit?usp=sharing**

#### 攻击目标

按对抗者的目标划分是另一种攻击分类方法，也就是说是否是为了特定分类目标。无目标攻击是（通用误差）寻找一个逼近原始样本的样本，使得模型误分类，但并不限定输出的目标必须属于哪一类；有目标攻击（特定误差）则是精心修改原始样本，以将原始样本从分类A被识别为分类B。

#### 对抗者的对攻击目标的了解程度

依据对抗者对攻击目标的了解程度，一般可粗略分为：黑盒，灰盒，白盒。黑盒攻击假定对抗者对攻击目标知之甚少，通常近能指导分类的输出，对模型的其他细节不清除；白盒攻击则假定攻击者非常了解被攻击模型，包括所使用的算法、特征集、训练数据等等；如果个对抗者知道的比黑盒多，而比白盒少，则称为灰盒攻击。

![boxes](boxes.png)

### 现代机器学习好比一座波将金村（Potemkin village）

Potemkin Village常被用来形容事物的表面和内在完全不同。在Goodfellow等人的论文中，现代机器学习算法在见过的数据上工作的很好，遇到数据点大概率不再已知数据的分布上时，就会出现问题。DNN尤其严重，正如之前看到的那张熊猫图片。

机器学习模型的脆弱性和鲁棒性从两个不同的角度促使人们来考虑算法的安全性，对于对抗样本的高置信度输出也在威胁着模型输出的完整性。

#### 快速梯度符号法（fast gradient sign method, FGSM)

FGSM采用的方法是，最大化样本的真值（Ground Truth）分类的误差，最小化攻击目标分类的误差。该方法产生若干像素来获得高损失率，本质上进行一次反向优化，也就是说将损失曲线在梯度损失相反的方向上推进。
$$
\eta=\epsilon\ sign(\nabla_{x} J(\theta,x,y))
$$
FGSM中的符号法是对真实梯度的逼近。虽然最精确的方法应该时使用真实梯度，但是梯度符号法却也很有效：$\epsilon$表示对抗强度（即允许的最大扰动范围），指示了在梯度方向的每个维度上的最大推进速度。

### 对抗训练

#### 非线性的效果

DNN的危机之一是其非线性所产生的易攻击性，即AE可以在数据空间中探索到更多的攻击点。如下图所示，模型的函数在多个数据点上线性分割，以使得NN可以更加逼近数据点。对训练数据的这种过拟合就产生了图中的“口袋”，如果模型函数落入口袋中，则并不匹配给定数据上的真值。

![capacity](capacity.png)

**图片来源：https://www.papernot.fr/files/16-mcdaniel-sp-machine-learning-in-adversarial-settings.pdf**

#### 解决方法

Szegedy等人将通过AE加入训练数据中来对抗这种攻击。使用多种技术产生落入这些口袋中的样本，从而找到模型中易受攻击的口袋并实现防御。增加此类额外的样本到训练数据中，就产生了一个新的模型，该模型不跟随原始模型去逼近数据点，而是产生一个平滑的、更精确的函数。

另一种方法是对抗正则化，即限制过拟合和AE的攻击性。Goodfellow等人提出可以用FGSM来进行正则化。他们的方法是用FGSM产生AE，然后再在模型上训练。通过连续更新AE到模型中，对抗区域就会逐渐变小。在他们的研究中，采用这种方法，AE的错误识别率可以从0.94%下降到0.84%。为了进一步减少错误，他们也通过增加模型大小和引入早期停止的方法来实现。使用这些技术，在基于FGSM的AE上的错误率可以从89.4%下降到17.9%。这说明，组合技术在减少AE的攻击能力上很有效。

### 对抗样本的迁移能力

如上所述，AE可以愚弄ML模型，使得高置信度的分类错误。尤其，AE可以愚弄分类器，但是却不影响人的识别。此外，能够入侵某种模型的样本也同样可以入侵其他分类器模型，这使得模型间可以交叉入侵。

#### 学习候选分类器

Papernot等人利用AE的可迁移性，用合成数据在远程DNN上训练得到了一个新的模型。通过少量查询来给数据打标签，就能训练一个候选模型用于精心构造AE。实验表明，经过候选模型训练后的AE中高达84.24%的比例可以愚弄远程DNN。

为了解释内部交叉技术的可迁移性，Papernot等人使用五种不同的MLA在MNIST数据上五种邻近的数据集上进行了实验。实验表明，在某个数据集上使用某种技术得到的AE可以不同程度的影响在其他数据集上采用不同技术训练得到的模型。此外，集成分类器也能有高达40%被愚弄机会。

------

— Team Panda:
 Christopher Geier, Faysal Hossain Shezan, Helen Simecek, Lawrence Hook, Nishant Jha

### 参考文献

[[1\]](https://arxiv.org/pdf/1412.6572.pdf) I.J. Goodfellow, J. Shlens, C. Szegedy, “Explaining and Harnessing Adversarial Examples.” *ArXiv e-prints*, December 2014.

[[2\]](https://arxiv.org/pdf/1712.03141.pdf) B. Biggio, F. Roli, “Wild patterns: Ten years after the rise of adversarial machine learning.” *arXiv preprint arXiv:1712.03141*, 2017.

[[3\]](https://homes.cs.washington.edu/~pedrod/papers/kdd04.pdf) N. Dalvi, P. Domingos, Mausam, S. Sanghai, D. Verma, “Adversarial classification,”” *Int’l Conf. Knowl. Disc. and Data Mining*, 2004, pp. 99–108.

[[4\]](https://ix.cs.uoregon.edu/~lowd/kdd05lowd.pdf) D. Lowd, C. Meek, “Adversarial learning,” *Int’l Conf. Knowl. Disc. and Data Mining*, ACM Press, Chicago, IL, USA, 2005, pp. 641–647.

[[5\]](https://arxiv.org/pdf/1611.03814.pdf) N. Papernot, P. McDaniel, A. Sinha, M. Wellman, “Towards the science of security and privacy in machine learning.” *IEEE European Symposium on Security and Privacy*, 2018.

[[6\]](https://arxiv.org/abs/1605.07277) N. Papernot, P.  Mcdaniel, I.J. Goodfellow, “Transferability in machine learning: from  phenomena to black-box attacks using adversarial samples” *arXiv preprint arXiv:1605.07277*, 2016.

[[7\]](https://arxiv.org/pdf/1312.6199.pdf) C. Szegedy, W.  Zaremba, I. Sutskever, J Bruna, D. Erhan, I.J. Goodfellow, R. Fergus.  “Intriguing properties of neural networks.” *ICLR,* abs/1312.6199, 2014.

------

## 第二课：机器学习中的隐私问题

2 Feb, 2018       · by Team Nematode    

今天我们将引入一些对理解ML中隐私问题的重要概念。当新的ML应用陈出不穷的时候，隐私问题随着学习算法气得作用越来越多，有时还成为了我们生活中的重要部分，也变得越来越引人关注。本文介绍了多种隐私问题及其常见的解决方案并不能有效保护个人隐私，并且探讨了黑盒ML模型中的成员推断攻击（membership inference attacks），也讨论了在药物遗传领域（用ML模型来指导病人治疗）涉及到的一些隐私案例。

### 成员推断攻击（membership inference attacks）

Reza Shokri, Marco Stronati, Congzheng Song, and Vitaly Shmatikov. *Membership Inference Attacks Against Machine Learning Models*. IEEE Symposium on Security and Privacy (“Oakland”) 2017. [[PDF](https://www.cs.cornell.edu/~shmat/shmat_oak17.pdf)]

Shokri等人试图通过输出上细微的数据泄漏来攻击黑盒机器学习模型（machine learning models, MLM），如果数据点的成员在黑盒模型的训练集上可以被识别，那么使用该机器学习服务（machine learning services，MLS）的用户的数据就会存在隐私泄漏风险。对于诸如Google Prediction和Amazon ML等机器学习服务尤其重要，如果他们没有能力保障训练数据的隐私，那么就会阻碍使用他们服务的用户量的发展。

这种攻击的基本想法是输出和输入之间有显著的、可理解的匹配模式，但是人是无法获得这种内在的模式的，但是理论上有无限数据的MLM却能做到。由于机器学习模型的可理解和模式评估的要求远远超出了人的辨识能力，使用MLM来攻击黑盒MLM就变得合乎情理。

对于一个用来攻击黑盒的MLM来讲，首先需要在一个能够检测其精确性的模型上进行再次训练。为了达到这个目的，就需要构造类似的模型用于评估，这些模型被称为影子模型，需要在原始模型上训练类似的对抗样本。为了产生训练数据，这些模型在黑盒上使用爬山法来寻找高置信度区域。然后用简单的数据分布来采样数据，这就能产生差不多精确的数据集。理想情况下，这些数据集仍然和目标模型具有同样的规模和分布。

攻击模型然后就可以在一组影子模型上进行训练，通过数据点是否在影子模型的训练集上来学习分类。该模型上的理论也可以用来定位影子模型的曲线上哪一段是过拟合，并且转换为成员。该项工作在目标模型上产生了70%到95%的攻击精度，并且几乎没有假阴性。

为了限制这种攻击的能力，可以用更多的正则化来最小化过拟合，随着曲线拟合程度越来越小，过拟合模式也会变得越来越不明显。差分隐私（Differential privacy）是一种更一般的解决方案，他定义了ML中隐私领域的当前状态。

### 差分隐私（differential privacy）

随着在不同社交平台上数据采集方面的暴涨，以及机器学习在个性化应用方面的显著增加，诸如个性化医疗、医学诊断、基因学、人脸识别等，对于人的敏感数据的收集是不可避免的。当处理个人信息时，至为重要的是保护数据集中任何个体的个人隐私。总之，必须要确保对抗者不能从数据集的细微信息中来推断个人信息的存在还是不存在，核心就是这里要谈的差分隐私。

为了很好的理解差分隐私，首先讨论一些用于保护个人隐私数据的可选方案，以识别在获得个人隐私时，是怎么失败的。

#### 无效的可选方案

1. 仅允许按组查询：直觉上，个人隐私数据可以通过限制到成组查询来保护。例如，一组可能的查询是：班上有多少学生得了A？但是，如果这么查询：除了Rick，有多少人得A？这就变得很糟糕了。基于这两次问答，最终可以推断Rick是否得A。
2. 在查询结果上增加随即噪音：增加随机噪音到查询结果上，是为了混淆输入和输出间的关系，但是对抗者可以通过反复查询来估计噪音的分布。因此，这种方法也不好。
3. 在查询结果上施加确定性扰动：将查询结果确定性的映射到向量空间中的另一个值，以混淆输入-输出的关系，但是在高维上这使得计算复杂性太大。
4. 敏感信息拒绝：容易且直接的方法是在执行任何查询前，都简单的拒绝提供敏感信息，但是这个操作却提示了敏感信息是否存在。
5. 让输出独立于任何个人信息：这种方法肯定不会泄露了个人信息的存在与否，但是却不切实际，因为通过数学归纳法可知，输出并依赖于数据集本身。
6. K-匿名：另一种混淆信息的方法是和$k$个其他的记录组成组，但是很不幸，在高维情况下，也还是很容易识别出个人信息
7. 语义安全：语义安全是密码学上的概念，它确保在可以或不可以访问输出（密文）的情况下，拥有辅助信息的对抗者的优势在密码上应该尽可能小。在我们的查询模式中，这个定义太严格，不允许从数据集上学习到任何有用的信息。

#### 差分隐私定义

差分隐私的形式化定义是：

> 称随机化算法$M$是$\epsilon$-差分隐私的，如果对于任何邻近的数据集$x$和$x^{'}$，以及可能的输出结果$Range(M)$的子集$C$，下式成立：
> $$
> P_{r}[M(x)\in C]\leq exp(\epsilon)\times P_{r}[M(x^{'})\in C]
> $$

换句话说，这意味着事件与某个人数据一起发生的机会和事件在没有某个人数据的情况下发生的机会受到隐私预算$\epsilon$的严格限制。或者说，如果该算法作用于任何相邻数据集，得到一个特定输出的概率都差不多，那么我们就说这个算法能达到差分隐私的效果。观察者通过观察输出结果很难察觉出数据集一点微小的变化，从而达到保护隐私的目的。

上述定义的另一个松弛版本为$ (\epsilon,\delta) $-差分隐私：
$$
P_{r}[M(x)\in C]\leq exp(\epsilon)\times P_{r}[M(x^{'})\in C]+\delta
$$

表示$M$以概率$(1-\delta)$保持$\epsilon$-差分隐私。

#### 差分隐私的属性



#### 带有$Laplace$噪音的差分隐私

为了确保函数$f(x)$具有$\epsilon$-差分隐私，添加$Laplace$噪音如下：
$$
f(x)+Laplace(0,\delta)^{d}
$$
其中，$\Delta f=max\|f(x)-f(x^{'})\|_{1}\ and\ \delta\geq\frac{\Delta f}{\epsilon}$.

假定有两个邻近的数据集$D$和$D^{'}$，保存了某个班级的学生的分数，$D$和$D^{'}$仅有一个学生记录不同。假定最小和最大分数分别是0和100，计算课程平均分的函数$f$的敏感性为$\frac{100-0}{4}=25$。那么，具有$\epsilon$-差分隐私的$D$的平均值为$\frac{65+83+77+556}{4}$，在结果上增加噪音$Laplace(0,\frac{25}{4})$，这就保留了$D$和$D^{'}$上学生差异的隐私。

### 药物学中的隐私问题

> Matthew Fredrikson, Eric Lantz, Eric and Jha, Somesh and Lin, Simon and Page, David and Ristenpart, Thomas *Privacy in Pharmacogenetics: An End-to-End Case Study of Personalized Warfarin Dosing*. USENIX Security Symposium 2014. [[PDF](https://www.usenix.org/system/files/conference/usenixsecurity14/sec14-paper-fredrikson-privacy.pdf)]

在Fredrikson 等人的研究中，他们分析了华法林（Warfrain ）药物（一种被广泛使用的抗凝血剂药物）的个性化剂量，发现华林的正确剂量很重要，过高或过低都会导致病人死亡。通过IWPC数据集（包含年龄、身高、体重、种族等人口学信息）、遗传标记库（CYP2C9/VKORC1）、病人的临床病历等数据来预测正确的华法林用量。在IWPC数据集上，已经发现线性回归是拟合数据的最佳学习模型，并且该模型已经用于医师计算华法林的初始剂量。

下面重点看一下对抗者怎么用上述模型的逆向版本来攻击病人的基因信息，首先假定对抗者看到的模型是黑盒的，正如先前所证明的，由于数据的高度线性，通过反向运行模型，从给定的华法林药剂用量中就可以预测敏感的基因信息。对抗者执行类似的计算来查找缺失参数的可能设置。在给定信息和逆向模型的情况下，该算法是最佳的，因为它可以最大程度地降低对抗者的错误预测率。和测试基准对比，逆向攻击模型的预测精度仅比理想预测低5%。攻击者计算确实变量的值，然后预测化法林剂量，最后就可以推测最可能的药物配置。

用差分隐私增加噪音就可以对抗逆向模型的攻击。但是，使用差异隐私却会降低训练后模型的效用。根据他们的模拟试验，作者声称不存在隐私预算可以防止模型反转，而又不会导致剂量过大的风险。

### Netflix比赛：隐私训练数据上的半监督深度学习

> Frank McSherry and Ilya Mironov, *Differentially Private Recommender Systems: Building Privacy into the Netflix Prize Contenders*. KDD 2009. [[PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2009/06/NetflixPrivacy.pdf)]

传统上的推荐系统通常并不强调隐私问题，对抗者可以通过随意创建多个账户来影响推荐推荐系统，这可能会产生不好的后果。研究人员已经在Netflix数据集上成功开发了与其他公共用户数据和之间强大的攻击链接。这意味者可以链接敏感信息作为推荐系统的输入，并进行推断。类似的实际示例还包括通过亚马逊的推荐系统来推断购买历史。

McSherry和Mironov的文章中在差分隐私框架上采用了导向推荐算法（因子模型和邻域模型）基于Netflix数据集开发了一个可提供隐私保障的推荐系统。如上一节所述，与先前的工作主要集中于限制用户数据访问的密码学解决方案不同，差分隐私通过排除来自输出数据的推断来实现隐私保护计算。通过这种做法，可以将更多不确定性或噪音添加到计算中。本文涉及的一个有趣的方面是隐私与准确性的权衡，在Netflix比赛的高维数据集上评估了他们的方法，评估方法是RMSE（root mean square error）,评估发现随着隐私质量的增加，推荐系统的精确性会逐渐下降。

隐私和精确性间的关系也被讨论，以研究在给定隐私参数的情况下，随着受保护隐私数据的增加，精确性是如何逐渐下降的。

### 结论

（略）

----

— Team Nematode: 
 Bargav Jayaraman, Guy “Jack” Verrier, Joshua Holtzman, Max Naylor, Nan Yang, Tanmoy Sen

----

### 参考文献

[[1\]](https://www.cs.cornell.edu/~shmat/shmat_oak17.pdf) R. Shokri, M. Stronati, C. Song, V. Shmatikov, “Membership Inference Attacks Against Machine Learning Models.” May 2017.

[[2\]](https://www.usenix.org/system/files/conference/usenixsecurity14/sec14-paper-fredrikson-privacy.pdf) M. Fredrikson, E. Lantz, S. Jha, S. Lin, D. Page, T. Ristenpart,  “Privacy in Pharmacogenetics: An End-to-End Case Study of Personalized  Warfarin Dosing.” August 2014.

[[3\]](https://www.microsoft.com/en-us/research/wp-content/uploads/2009/06/NetflixPrivacy.pdf) F. McSherry, I. Mironov, “Differentially Private Recommender Systems:  Building Privacy into the Netflix Prize Contenders.” June 2009.

[[4\]](https://www.cs.utexas.edu/~shmat/shmat_oak08netflix.pdf) A. Narayanan, V. Shmatikov, “Robust De-anonymization of Large Sparse Datasets.” May 2008.

[[5\]](https://www.cs.utexas.edu/~shmat/shmat_oak11ymal.pdf) J. A. Calandrino, A. Kilzer, A. Narayanan, E. W. Felten, V. Shmatikov,  “‘You Might Also Like’: Privacy Risks of Collaborative Filtering.” May  2011.

[[6\]](http://www.lrdc.pitt.edu/schunn/cdi2009/presentations/Dwork.pdf) C. Dwork, “Differential Privacy and Pan-Private Algorithms.” August 2016.

[[7\]](https://www.youtube.com/watch?v=OfWj89oRD7g) C. Dwork, “Differential Privacy - Lecture 1”. August 2016.

----

## 第三课：对抗机器学习

9 Feb, 2018  · by Team Gibbon    

本周的主题包含了已经提出的一些对抗样本攻击和防御技术，根本问题是机器学习技术假定训练和测试数据服从同分布而产生的。


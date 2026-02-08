# 计算机词汇手册 C：人工智能与机器学习
**收录词汇：500 词 | 主题：AI, ML, Deep Learning & NLP**
> 格式说明：每词标注 IPA 音标，例句采用真实 AI/ML 场景，附搭配、同/反义词与相关术语。

---

## 机器学习基础 (1-100)

### 1. activation /ˌæktɪˈveɪʃən/
**n.** 激活（函数）*The ReLU activation function introduces non-linearity into the network.* (ReLU激活函数为网络引入非线性。)*Sigmoid activation squashes values between 0 and 1.* (Sigmoid激活函数将值压缩到0和1之间。)
▸ 搭配: activation function / activation layer / activation map
▸ 同义: excitation | 反义: deactivation
▸ 相关术语: ReLU, sigmoid, tanh, softmax

### 2. algorithm /ˈælɡərɪðəm/
**n.** 算法 *The training algorithm optimizes weights through gradient descent.* (训练算法通过梯度下降优化权重。)*Machine learning algorithms learn patterns from data automatically.* (机器学习算法从数据中自动学习模式。)
▸ 搭配: training algorithm / learning algorithm / optimization algorithm
▸ 同义: procedure, method | 反义: —
▸ 相关术语: gradient descent, backpropagation, SGD

### 3. bias /ˈbaɪəs/
**n.** 偏差；偏置项 *Bias in the model causes poor generalization on unseen data.* (模型中的偏差导致在未见数据上的泛化能力差。)*Adding a bias term helps the network fit the intercept.* (添加偏置项帮助网络拟合截距。)
▸ 搭配: bias term / bias in AI / algorithmic bias
▸ 同义: offset, intercept | 反义: fairness
▸ 相关术语: weight, parameter, variance

### 4. classification /ˌklæsɪfɪˈkeɪʃən/
**n.** 分类 *Image classification tasks assign each image to a category.* (图像分类任务将每个图像分配到一个类别。)*Binary classification distinguishes between two classes.* (二分类区分两个类别。)
▸ 搭配: classification model / classification task / multi-class classification
▸ 同义: categorization | 反义: regression
▸ 相关术语: classifier, label, categorical

### 5. clustering /ˈklʌstərɪŋ/
**n.** 聚类 *K-means clustering groups similar data points together.* (K均值聚类将相似的数据点分组。)*Unsupervised clustering discovers hidden patterns without labels.* (无监督聚类在没有标签的情况下发现隐藏模式。)
▸ 搭配: clustering algorithm / hierarchical clustering / density-based clustering
▸ 同义: grouping | 反义: classification
▸ 相关术语: k-means, DBSCAN, centroid

### 6. convergence /kənˈvɜːrdʒəns/
**n.** 收敛 *Training loss convergence indicates the model is learning properly.* (训练损失收敛表明模型学习正常。)*Slow convergence suggests low learning rate.* (缓慢收敛表明学习率低。)
▸ 搭配: convergence criterion / convergence rate / loss convergence
▸ 同义: stabilization | 反义: divergence
▸ 相关术语: learning rate, epoch, gradient descent

### 7. cross-entropy /ˌkrɔːs ˈentrəpi/
**n.** 交叉熵 *Cross-entropy loss measures the difference between predicted and actual distributions.* (交叉熵损失测量预测分布和实际分布之间的差异。)*Binary cross-entropy is used for two-class problems.* (二元交叉熵用于二分类问题。)
▸ 搭配: cross-entropy loss / categorical cross-entropy / binary cross-entropy
▸ 同义: log loss | 反义: —
▸ 相关术语: loss function, entropy, KL divergence

### 8. dataset /ˈdeɪtəsɛt/
**n.** 数据集 *The training dataset contains thousands of labeled examples.* (训练数据集包含数千个标记示例。)*Preprocessing the dataset improves model performance.* (预处理数据集改进模型性能。)
▸ 搭配: training dataset / validation dataset / test dataset
▸ 同义: corpus, collection | 反义: —
▸ 相关术语: training set, test set, split

### 9. dimensionality reduction /dɪˌmenʃənˈæləti rɪˈdʌkʃən/
**n.** 降维 *PCA performs dimensionality reduction by projecting to principal components.* (PCA通过投影到主成分来执行降维。)*Dimensionality reduction reduces computational cost and memory usage.* (降维降低计算成本和内存使用。)
▸ 搭配: dimensionality reduction technique / feature reduction / PCA
▸ 同义: feature compression | 反义: —
▸ 相关术语: PCA, t-SNE, embedding

### 10. dropout /ˈdrɔːpaʊt/
**n.** 随机失活 *Dropout randomly deactivates neurons during training to prevent overfitting.* (Dropout在训练期间随机停用神经元以防止过拟合。)*A dropout rate of 0.5 means half the neurons are randomly dropped.* (0.5的dropout率表示一半的神经元被随机删除。)
▸ 搭配: dropout layer / dropout rate / spatial dropout
▸ 同义: regularization | 反义: —
▸ 相关术语: overfitting, regularization, L1, L2

### 11. epoch /ˈɛpɒk/
**n.** 轮次 *One epoch means the model sees all training data once.* (一个epoch意味着模型查看所有训练数据一次。)*Training for 100 epochs improves model accuracy progressively.* (训练100个轮次逐步改进模型准确性。)
▸ 搭配: training epoch / epoch number / early stopping
▸ 同义: iteration | 反义: —
▸ 相关术语: batch, iteration, learning rate

### 12. evaluation /ɪˌvæljuˈeɪʃən/
**n.** 评估 *Model evaluation on validation set ensures generalization.* (在验证集上进行模型评估确保泛化。)*Multiple evaluation metrics provide comprehensive performance assessment.* (多个评估指标提供全面的性能评估。)
▸ 搭配: model evaluation / evaluation metric / evaluation set
▸ 同义: assessment, testing | 反义: training
▸ 相关术语: accuracy, precision, recall, F1 score

### 13. feature /ˈfiːtʃər/
**n.** 特征 *Relevant features improve model accuracy and reduce noise.* (相关特征改进模型准确性并减少噪声。)*Feature extraction transforms raw data into meaningful representations.* (特征提取将原始数据转换为有意义的表示。)
▸ 搭配: feature extraction / feature selection / feature engineering
▸ 同义: attribute, variable | 反义: —
▸ 相关术语: feature map, feature vector, dimensionality reduction

### 14. feature engineering /ˈfiːtʃər ˌɛndʒɪˈnɪərɪŋ/
**n.** 特征工程 *Feature engineering creates new features from existing data.* (特征工程从现有数据创建新特征。)*Domain knowledge guides effective feature engineering.* (领域知识指导有效的特征工程。)
▸ 搭配: feature engineering process / feature creation / manual feature engineering
▸ 同义: feature crafting | 反义: automatic feature learning
▸ 相关术语: feature extraction, feature selection, domain knowledge

### 15. feature selection /ˈfiːtʃər səˈlɛkʃən/
**n.** 特征选择 *Feature selection removes redundant features to improve efficiency.* (特征选择删除冗余特征以改进效率。)*Forward selection iteratively adds most important features.* (前向选择迭代地添加最重要的特征。)
▸ 搭配: feature selection method / feature importance / backward elimination
▸ 同义: variable selection | 反义: feature extraction
▸ 相关术语: feature engineering, dimensionality reduction, correlation

### 16. feedforward /ˈfɛdˌfɔːrwərd/
**adj.** 前馈的 *Feedforward networks process data in one direction without cycles.* (前馈网络在没有循环的单一方向处理数据。)*Simple feedforward architecture is easy to understand and implement.* (简单的前馈架构易于理解和实现。)
▸ 搭配: feedforward network / feedforward layer / feedforward propagation
▸ 同义: unidirectional | 反义: recurrent
▸ 相关术语: neural network, propagation, backpropagation

### 17. generalization /ˌdʒɛnərəlaɪˈzeɪʃən/
**n.** 泛化 *Good generalization means the model performs well on unseen data.* (良好的泛化意味着模型在未见数据上表现良好。)*Poor generalization indicates overfitting to training data.* (泛化能力差表示过度拟合训练数据。)
▸ 搭配: generalization error / generalization ability / overfitting
▸ 同义: adaptability | 反义: overfitting
▸ 相关术语: validation, test set, regularization

### 18. gradient /ˈɡreɪdiənt/
**n.** 梯度 *Gradients indicate the direction to update weights.* (梯度指示更新权重的方向。)*Computing gradients via backpropagation enables efficient learning.* (通过反向传播计算梯度可以实现有效学习。)
▸ 搭配: gradient descent / gradient computation / gradient clipping
▸ 同义: slope, derivative | 反义: —
▸ 相关术语: backpropagation, chain rule, partial derivative

### 19. gradient descent /ˈɡreɪdiənt dɪˈsɛnt/
**n.** 梯度下降 *Gradient descent minimizes loss by iteratively moving toward negative gradients.* (梯度下降通过迭代地沿负梯度方向移动来最小化损失。)*Stochastic gradient descent uses mini-batches for faster updates.* (随机梯度下降使用小批次进行更快的更新。)
▸ 搭配: stochastic gradient descent (SGD) / mini-batch gradient descent / gradient descent optimization
▸ 同义: optimization algorithm | 反义: gradient ascent
▸ 相关术语: learning rate, momentum, Adam, convergence

### 20. hyperparameter /ˌhaɪpərˈpærəmɪtər/
**n.** 超参数 *Hyperparameter tuning optimizes learning rate, batch size, and regularization strength.* (超参数调整优化学习率、批大小和正则化强度。)*Grid search systematically explores hyperparameter combinations.* (网格搜索系统地探索超参数组合。)
▸ 搭配: hyperparameter tuning / hyperparameter optimization / hyperparameter search
▸ 同义: configuration parameter | 反义: parameter
▸ 相关术语: parameter, learning rate, batch size, regularization

### 21. inference /ˈɪnfərəns/
**n.** 推理 *Model inference generates predictions on new data.* (模型推理对新数据生成预测。)*Inference latency must be minimized for real-time applications.* (推理延迟必须最小化以应用于实时应用。)
▸ 搭配: inference engine / inference time / inference cost
▸ 同义: prediction, deployment | 反义: training
▸ 相关术语: prediction, forward pass, inference optimization

### 22. input /ˈɪnpʊt/
**n.** 输入 *Input features are normalized before feeding into the network.* (输入特征在输入网络前进行归一化。)*The input layer has nodes matching the number of features.* (输入层有与特征数量相匹配的节点。)
▸ 搭配: input data / input feature / input layer
▸ 同义: feature, variable | 反义: output
▸ 相关术语: feature, normalization, preprocessing

### 23. label /ˈleɪbəl/
**n.** 标签 *Labeled data is essential for supervised learning.* (标记数据对监督学习至关重要。)*Each training example has a corresponding label for classification.* (每个训练示例有对应的分类标签。)
▸ 搭配: label data / label annotation / label distribution
▸ 同义: annotation, target | 反义: unlabeled
▸ 相关术语: target, supervised learning, annotation

### 24. learning rate /ˈlɜːrnɪŋ reɪt/
**n.** 学习率 *A high learning rate risks overshooting the optimal solution.* (高学习率有超过最优解的风险。)*Adaptive learning rates adjust automatically during training.* (自适应学习率在训练期间自动调整。)
▸ 搭配: learning rate schedule / learning rate decay / adaptive learning rate
▸ 同义: step size | 反义: —
▸ 相关术语: hyperparameter, gradient descent, momentum, Adam

### 25. loss function /lɔːs ˈfʌŋkʃən/
**n.** 损失函数 *The loss function quantifies the difference between predictions and targets.* (损失函数量化预测和目标之间的差异。)*MSE loss is common for regression tasks.* (MSE损失对回归任务很常见。)
▸ 搭配: loss function optimization / loss computation / loss minimization
▸ 同义: objective function, cost function | 反义: reward
▸ 相关术语: cost function, MSE, cross-entropy, gradient descent

### 26. machine learning /məˈʃiːn ˈlɜːrnɪŋ/
**n.** 机器学习 *Machine learning enables computers to learn from data without explicit programming.* (机器学习使计算机能够从数据中学习，无需显式编程。)*Supervised machine learning requires labeled training data.* (监督机器学习需要标记的训练数据。)
▸ 搭配: machine learning model / machine learning algorithm / machine learning pipeline
▸ 同义: statistical learning | 反义: rule-based systems
▸ 相关术语: supervised learning, unsupervised learning, deep learning

### 27. metric /ˈmɛtrɪk/
**n.** 指标 *Accuracy is a common metric for classification problems.* (准确性是分类问题的常见指标。)*Multiple metrics provide a more complete picture of model performance.* (多个指标提供模型性能的更完整图景。)
▸ 搭配: evaluation metric / performance metric / metrics comparison
▸ 同义: measure, indicator | 反义: —
▸ 相关术语: accuracy, precision, recall, F1 score, AUC

### 28. model /ˈmɑːdəl/
**n.** 模型 *A trained model makes predictions on new inputs.* (训练后的模型对新输入进行预测。)*Model complexity affects both accuracy and interpretability.* (模型复杂性影响准确性和可解释性。)
▸ 搭配: machine learning model / neural network model / trained model
▸ 同义: algorithm implementation | 反义: —
▸ 相关术语: training, inference, architecture

### 29. neuron /ˈnjʊrɑːn/
**n.** 神经元 *Each neuron computes a weighted sum and applies activation.* (每个神经元计算加权和并应用激活函数。)*Neurons in hidden layers extract abstract features.* (隐藏层中的神经元提取抽象特征。)
▸ 搭配: neuron unit / neuron activation / hidden neuron
▸ 同义: unit, node | 反义: —
▸ 相关术语: neural network, layer, weight, activation

### 30. optimization /ˌɑːptɪməˈzeɪʃən/
**n.** 优化 *Optimization algorithms minimize the loss function during training.* (优化算法在训练期间最小化损失函数。)*Adam optimizer combines adaptive learning rates with momentum.* (Adam优化器结合了自适应学习率和动量。)
▸ 搭配: optimization algorithm / optimization process / model optimization
▸ 同义: tuning, adjustment | 反义: —
▸ 相关术语: gradient descent, Adam, SGD, momentum

### 31. output /ˈaʊtpʊt/
**n.** 输出 *The output layer produces predictions for classification tasks.* (输出层为分类任务生成预测。)*Output values are interpreted based on the task type.* (输出值根据任务类型进行解释。)
▸ 搭配: output layer / output prediction / output value
▸ 同义: prediction, result | 反义: input
▸ 相关术语: input, output layer, prediction

### 32. overfitting /ˌoʊvərˈfɪtɪŋ/
**n.** 过拟合 *Overfitting occurs when the model memorizes training data instead of learning patterns.* (当模型记忆训练数据而不是学习模式时发生过拟合。)*Regularization and dropout mitigate overfitting risk.* (正则化和dropout缓解过拟合风险。)
▸ 搭配: overfitting problem / prevent overfitting / overfitting detection
▸ 同义: memorization | 反义: underfitting
▸ 相关术语: regularization, dropout, validation set, early stopping

### 33. parameter /pəˈræmɪtər/
**n.** 参数 *Model parameters are learned during training via backpropagation.* (模型参数通过反向传播在训练期间学习。)*The number of parameters determines model capacity and computational requirements.* (参数的数量决定了模型容量和计算要求。)
▸ 搭配: model parameter / parameter learning / parameter update
▸ 同义: weight | 反义: hyperparameter
▸ 相关术语: weight, bias, hyperparameter, learning

### 34. prediction /prɪˈdɪkʃən/
**n.** 预测 *Predictions are made by applying the trained model to new inputs.* (通过将训练后的模型应用于新输入来进行预测。)*Prediction accuracy depends on model quality and data distribution shift.* (预测准确性取决于模型质量和数据分布转移。)
▸ 搭配: prediction accuracy / prediction probability / prediction error
▸ 同义: forecast, inference | 反义: actual value
▸ 相关术语: inference, model, confidence score

### 35. precision /prɪˈsɪʒən/
**n.** 精确率 *Precision measures the proportion of positive predictions that are correct.* (精确率测量正确的正预测的比例。)*High precision is critical in medical diagnosis systems.* (高精确率在医学诊断系统中至关重要。)
▸ 搭配: precision score / precision-recall tradeoff / high precision
▸ 同义: positive predictive value | 反义: recall
▸ 相关术语: recall, F1 score, confusion matrix, accuracy

### 36. recall /rɪˈkɔːl/
**n.** 召回率 *Recall measures the proportion of actual positives correctly identified.* (召回率测量正确识别的实际正例的比例。)*In fraud detection, high recall is prioritized to catch most fraudulent cases.* (在欺诈检测中，优先考虑高召回率以捕获大多数欺诈案例。)
▸ 搭配: recall score / recall rate / sensitivity
▸ 同义: sensitivity, true positive rate | 反义: precision
▸ 相关术语: precision, F1 score, confusion matrix, ROC

### 37. regression /rɪˈɡrɛʃən/
**n.** 回归 *Linear regression predicts continuous values from input features.* (线性回归从输入特征预测连续值。)*Logistic regression is used for binary classification despite its name.* (尽管其名称，逻辑回归用于二分类。)
▸ 搭配: linear regression / logistic regression / regression task
▸ 同义: curve fitting | 反义: classification
▸ 相关术语: classification, continuous output, MSE

### 38. regularization /ˌrɛɡjələraɪˈzeɪʃən/
**n.** 正则化 *L1 and L2 regularization penalize large weights to prevent overfitting.* (L1和L2正则化对大权重施加惩罚以防止过拟合。)*Regularization strength is controlled by a hyperparameter lambda.* (正则化强度由超参数lambda控制。)
▸ 搭配: L1 regularization / L2 regularization / regularization strength
▸ 同义: weight penalty | 反义: —
▸ 相关术语: L1, L2, dropout, overfitting, generalization

### 39. reinforcement learning /ˌrɛɪnˈfɔːrsmənt ˈlɜːrnɪŋ/
**n.** 强化学习 *Reinforcement learning trains agents through interaction with environments and reward signals.* (强化学习通过与环境的交互和奖励信号训练代理。)*AlphaGo uses deep reinforcement learning to play Go at superhuman level.* (AlphaGo使用深度强化学习以超人水平下围棋。)
▸ 搭配: reinforcement learning algorithm / deep reinforcement learning / reward signal
▸ 同义: reward-based learning | 反义: supervised learning
▸ 相关术语: agent, environment, reward, policy, Q-learning

### 40. semi-supervised /ˌsɛmiaɪˈsuːpərvaɪzd/
**adj.** 半监督的 *Semi-supervised learning leverages both labeled and unlabeled data.* (半监督学习利用标记和未标记的数据。)*Self-training is a semi-supervised technique using confidence predictions.* (自我训练是使用置信度预测的半监督技术。)
▸ 搭配: semi-supervised learning / semi-supervised method / pseudo-labeling
▸ 同义: hybrid learning | 反义: fully supervised
▸ 相关术语: supervised learning, unsupervised learning, self-training

### 41. supervised learning /ˈsuːpərvaɪzd ˈlɜːrnɪŋ/
**n.** 监督学习 *Supervised learning requires labeled training data with input-output pairs.* (监督学习需要带有输入-输出对的标记训练数据。)*Classification and regression are primary supervised learning tasks.* (分类和回归是主要的监督学习任务。)
▸ 搭配: supervised learning task / supervised training / fully supervised
▸ 同义: labeled learning | 反义: unsupervised learning
▸ 相关术语: label, classification, regression, training

### 42. target /ˈtɑːrɡɪt/
**n.** 目标值 *The target variable is what the model aims to predict.* (目标变量是模型旨在预测的内容。)*Target distribution imbalance affects model performance on minority classes.* (目标分布不平衡影响少数类的模型性能。)
▸ 搭配: target variable / target value / target prediction
▸ 同义: label, output | 反义: feature, input
▸ 相关术语: label, prediction, output

### 43. training /ˈtreɪnɪŋ/
**n.** 训练 *Model training iteratively updates parameters to minimize loss.* (模型训练迭代地更新参数以最小化损失。)*Training stops when validation performance plateaus to prevent overfitting.* (当验证性能平台时停止训练以防止过拟合。)
▸ 搭配: model training / training process / training data
▸ 同义: learning | 反义: inference
▸ 相关术语: epoch, batch, learning rate, optimization

### 44. underfitting /ˌʌndərˈfɪtɪŋ/
**n.** 欠拟合 *Underfitting happens when the model is too simple to capture data complexity.* (当模型太简单而无法捕获数据复杂性时发生欠拟合。)*Increasing model capacity or training longer can address underfitting.* (增加模型容量或更长时间的训练可以解决欠拟合。)
▸ 搭配: underfitting problem / prevent underfitting / underfitting detection
▸ 同义: poor fit | 反义: overfitting
▸ 相关术语: overfitting, model capacity, complexity

### 45. unsupervised learning /ˌʌnsuːˈpɜːrvɪzd ˈlɜːrnɪŋ/
**n.** 无监督学习 *Unsupervised learning discovers patterns in unlabeled data.* (无监督学习在未标记的数据中发现模式。)*Clustering and dimensionality reduction are typical unsupervised tasks.* (聚类和降维是典型的无监督任务。)
▸ 搭配: unsupervised learning algorithm / unsupervised method / unsupervised training
▸ 同义: unlabeled learning | 反义: supervised learning
▸ 相关术语: clustering, dimensionality reduction, unlabeled data

### 46. validation /ˌvælɪˈdeɪʃən/
**n.** 验证 *Validation on a held-out set assesses generalization before testing.* (在保留集上进行验证在测试前评估泛化。)*Validation metrics guide hyperparameter tuning decisions.* (验证指标指导超参数调整决策。)
▸ 搭配: validation set / validation loss / validation metric
▸ 同义: verification, assessment | 反义: training
▸ 相关术语: test set, training set, cross-validation, evaluation

### 47. variance /ˈværiəns/
**n.** 方差 *High variance indicates the model is sensitive to training data fluctuations.* (高方差表示模型对训练数据波动敏感。)*The bias-variance tradeoff balances model simplicity and accuracy.* (偏差-方差权衡平衡模型简单性和准确性。)
▸ 搭配: variance reduction / bias-variance tradeoff / model variance
▸ 同义: sensitivity | 反义: bias
▸ 相关术语: bias, bias-variance tradeoff, overfitting, regularization

### 48. weight /weɪt/
**n.** 权重 *Weights are learned parameters that determine neuron connections' strength.* (权重是决定神经元连接强度的学习参数。)*Weight initialization significantly affects training stability and convergence.* (权重初始化显著影响训练稳定性和收敛。)
▸ 搭配: weight update / weight initialization / weight decay
▸ 同义: parameter, coefficient | 反义: —
▸ 相关术语: parameter, bias, backpropagation, gradient

### 49. accuracy /ˈækjərəsi/
**n.** 准确率 *Accuracy measures the fraction of correct predictions among all predictions.* (准确率测量所有预测中正确预测的比例。)*High accuracy on imbalanced datasets can be misleading.* (在不平衡数据集上的高准确率可能具有误导性。)
▸ 搭配: accuracy score / accuracy metric / accuracy improvement
▸ 同义: correctness, success rate | 反义: error rate
▸ 相关术语: precision, recall, F1 score, confusion matrix

### 50. Adam /ˈædəm/
**n.** Adam优化器 *Adam combines adaptive learning rates with momentum for efficient optimization.* (Adam结合了自适应学习率和动量以实现高效优化。)*Adam is widely used in deep learning due to its robustness.* (由于其鲁棒性，Adam在深度学习中广泛使用。)
▸ 搭配: Adam optimizer / Adam algorithm / Adam convergence
▸ 同义: optimization algorithm | 反义: —
▸ 相关术语: SGD, momentum, learning rate, optimizer

## 深度学习 (51-150)

### 51. attention /əˈtenʃən/
**n.** 注意力机制 *Attention mechanisms allow models to focus on relevant parts of input.* (注意力机制允许模型聚焦于输入的相关部分。)*Self-attention computes relationships between all positions in a sequence.* (自注意力计算序列中所有位置之间的关系。)
▸ 搭配: attention mechanism / self-attention / multi-head attention
▸ 同义: focus mechanism | 反义: —
▸ 相关术语: transformer, self-attention, positional encoding

### 52. autoencoder /ˌɔːtoʊɪnˈkoʊdər/
**n.** 自编码器 *Autoencoders learn compressed representations through reconstruction.* (自编码器通过重建学习压缩表示。)*Variational autoencoders generate new samples from learned distributions.* (变分自编码器从学习的分布生成新样本。)
▸ 搭配: autoencoder architecture / variational autoencoder (VAE) / denoising autoencoder
▸ 同义: encoder-decoder | 反义: —
▸ 相关术语: encoder, decoder, representation learning, VAE

### 53. backpropagation /ˌbækprɒpəˈɡeɪʃən/
**n.** 反向传播 *Backpropagation computes gradients efficiently using the chain rule.* (反向传播使用链式法则高效地计算梯度。)*Backpropagation enables training of deep neural networks.* (反向传播使深度神经网络的训练成为可能。)
▸ 搭配: backpropagation algorithm / backpropagation error / gradient computation
▸ 同义: error backpropagation | 反义: forward propagation
▸ 相关术语: chain rule, gradient, neural network, training

### 54. batch normalization /bætʃ ˌnɔːrməlaɪˈzeɪʃən/
**n.** 批量归一化 *Batch normalization normalizes layer inputs to accelerate training.* (批量归一化规范化层输入以加速训练。)*Batch normalization reduces internal covariate shift in deep networks.* (批量归一化减少深层网络中的内部协变量转移。)
▸ 搭配: batch normalization layer / batch normalization parameter / instance normalization
▸ 同义: layer normalization | 反义: —
▸ 相关术语: normalization, layer normalization, training acceleration

### 55. BERT /bɜːrt/
**n.** BERT模型 *BERT pre-trains on masked language modeling for NLP tasks.* (BERT在掩码语言建模上进行预训练以用于NLP任务。)*BERT achieves state-of-the-art performance on many language understanding benchmarks.* (BERT在许多语言理解基准上达到最先进的性能。)
▸ 搭配: BERT model / BERT pre-training / BERT fine-tuning
▸ 同义: language model | 反义: —
▸ 相关术语: pre-training, fine-tuning, transformer, NLP

### 56. chain rule /tʃeɪn ruːl/
**n.** 链式法则 *The chain rule enables efficient gradient computation in backpropagation.* (链式法则在反向传播中实现高效的梯度计算。)*Chain rule breaks down complex derivatives into products of simpler ones.* (链式法则将复杂导数分解为更简单导数的乘积。)
▸ 搭配: chain rule application / chain rule derivative / chain rule computation
▸ 同义: composite function rule | 反义: —
▸ 相关术语: backpropagation, gradient, derivative, calculus

### 57. CNN /ˌsiː ɛn ˈɛn/
**n.** 卷积神经网络 *CNNs extract spatial features through convolutional layers.* (CNN通过卷积层提取空间特征。)*CNNs dominate computer vision tasks due to their efficiency.* (由于其效率，CNN在计算机视觉任务中占主导地位。)
▸ 搭配: CNN architecture / CNN layer / convolutional neural network
▸ 同义: convolutional neural network | 反义: RNN
▸ 相关术语: convolution, filter, pooling, feature map

### 58. convolution /ˌkɑːnvəˈluːʃən/
**n.** 卷积 *Convolution slides a kernel across input to extract local features.* (卷积在输入上滑动核以提取局部特征。)*Multiple convolution layers stack to capture hierarchical patterns.* (多个卷积层堆叠以捕获分层模式。)
▸ 搭配: convolution layer / convolution operation / convolution filter
▸ 同义: convolution operation | 反义: —
▸ 相关术语: kernel, filter, stride, padding, feature map

### 59. decoder /diːˈkoʊdər/
**n.** 解码器 *Decoder converts encoded representations back to original format.* (解码器将编码的表示转换回原始格式。)*Transformer decoder uses self-attention and cross-attention mechanisms.* (Transformer解码器使用自注意力和交叉注意力机制。)
▸ 搭配: decoder layer / sequence-to-sequence decoder / transformer decoder
▸ 同义: decompressor | 反义: encoder
▸ 相关术语: encoder, sequence-to-sequence, transformer

### 60. deep learning /ˈdiːp ˈlɜːrnɪŋ/
**n.** 深度学习 *Deep learning uses neural networks with multiple layers to learn hierarchical representations.* (深度学习使用具有多个层的神经网络来学习分层表示。)*Deep learning has revolutionized computer vision and natural language processing.* (深度学习已经彻底改变了计算机视觉和自然语言处理。)
▸ 搭配: deep learning model / deep learning application / deep learning architecture
▸ 同义: deep neural networks | 反义: shallow learning
▸ 相关术语: neural network, deep network, representation learning

### 61. dense layer /dɛns ˈleɪər/
**n.** 全连接层 *Dense layers have neurons connected to all previous layer neurons.* (密集层的神经元连接到所有先前层的神经元。)*Dense layers are typically used at the end of CNN for classification.* (密集层通常在CNN的末端用于分类。)
▸ 搭配: dense layer / fully connected layer / dense connection
▸ 同义: fully connected layer | 反义: sparse layer
▸ 相关术语: neural network, layer, fully connected

### 62. diffusion model /dɪˈfjuːʒən ˈmɑːdəl/
**n.** 扩散模型 *Diffusion models generate images by iteratively denoising from random noise.* (扩散模型通过从随机噪声迭代去噪来生成图像。)*DALL-E 2 uses diffusion models to generate high-quality images from text.* (DALL-E 2使用扩散模型从文本生成高质量图像。)
▸ 搭配: diffusion model / diffusion process / reverse diffusion
▸ 同义: generative model | 反义: —
▸ 相关术语: generative model, image generation, denoising

### 63. embedding /ɪmˈbɛdɪŋ/
**n.** 嵌入 *Embeddings represent words as dense vectors in semantic space.* (嵌入将单词表示为语义空间中的密集向量。)*Pre-trained embeddings capture rich semantic and syntactic information.* (预训练的嵌入捕获丰富的语义和句法信息。)
▸ 搭配: word embedding / embedding layer / embedding vector
▸ 同义: vector representation | 反义: —
▸ 相关术语: word2vec, GloVe, representation learning

### 64. encoder /ɪnˈkoʊdər/
**n.** 编码器 *Encoder compresses input into a fixed-size representation.* (编码器将输入压缩为固定大小的表示。)*Transformer encoder uses self-attention to model relationships between inputs.* (Transformer编码器使用自注意力来模型化输入之间的关系。)
▸ 搭配: encoder layer / encoder architecture / encoder-decoder
▸ 同义: compressor | 反义: decoder
▸ 相关术语: decoder, sequence-to-sequence, transformer

### 65. exploding gradient /ɪkˈsploʊdɪŋ ˈɡreɪdiənt/
**n.** 梯度爆炸 *Exploding gradients cause training instability and parameter divergence.* (梯度爆炸导致训练不稳定和参数发散。)*Gradient clipping is used to prevent exploding gradients in RNNs.* (梯度裁剪用于防止RNN中的梯度爆炸。)
▸ 搭配: exploding gradient problem / gradient clipping / gradient explosion
▸ 同义: gradient instability | 反义: vanishing gradient
▸ 相关术语: vanishing gradient, gradient clipping, RNN

### 66. feature map /ˈfiːtʃər mæp/
**n.** 特征图 *Feature maps capture detected patterns at different positions and scales.* (特征图在不同位置和尺度捕获检测到的模式。)*Early feature maps detect low-level patterns like edges and colors.* (早期特征图检测低级模式，如边缘和颜色。)
▸ 搭配: feature map / feature extraction map / activation map
▸ 同义: activation map | 反义: —
▸ 相关术语: convolution, filter, CNN, receptive field

### 67. filter /ˈfɪltər/
**n.** 滤波器 *Convolutional filters learn to detect specific patterns in images.* (卷积滤波器学习检测图像中的特定模式。)*Multiple filters in each layer capture diverse feature patterns.* (每层中的多个滤波器捕获不同的特征模式。)
▸ 搭配: convolutional filter / filter size / filter learning
▸ 同义: kernel | 反义: —
▸ 相关术语: kernel, convolution, CNN, feature extraction

### 68. fine-tuning /ˌfaɪnˈtjuːnɪŋ/
**n.** 微调 *Fine-tuning adapts pre-trained models to new specific tasks.* (微调将预训练模型适配到新的特定任务。)*Fine-tuning requires fewer labeled examples than training from scratch.* (微调需要的标记示例比从头开始训练的要少。)
▸ 搭配: fine-tuning process / fine-tuning training / fine-tuning strategy
▸ 同义: adaptation | 反义: training from scratch
▸ 相关术语: pre-training, transfer learning, adaptation

### 69. fully connected /ˌfʊli kəˈnɛktɪd/
**n.** 全连接 *Fully connected layers have each neuron connected to all previous neurons.* (全连接层的每个神经元都连接到所有先前的神经元。)*Fully connected layers at the end map features to class probabilities.* (末端的全连接层将特征映射到类概率。)
▸ 搭配: fully connected layer / fully connected network / fully connected connection
▸ 同义: dense layer | 反义: sparse connection
▸ 相关术语: dense layer, neural network, layer

### 70. GAN /ɡæn/
**n.** 生成对抗网络 *GANs pit a generator against a discriminator to create realistic data.* (GAN将生成器与判别器对抗以创建真实数据。)*StyleGAN produces high-quality synthetic images of faces.* (StyleGAN生成高质量的合成面部图像。)
▸ 搭配: GAN architecture / GAN training / generative adversarial network
▸ 同义: generative adversarial network | 反义: —
▸ 相关术语: generator, discriminator, adversarial, image generation

### 71. GRU /ˌdʒiː ɑːr ˈjuː/
**n.** 门控循环单元 *GRU is a simplified alternative to LSTM with fewer parameters.* (GRU是LSTM的简化替代品，参数较少。)*GRU gates control how information flows through the network.* (GRU门控制信息如何通过网络流动。)
▸ 搭配: GRU unit / GRU layer / gated recurrent unit
▸ 同义: gated recurrent unit | 反义: vanilla RNN
▸ 相关术语: LSTM, RNN, gating mechanism, recurrent

### 72. hidden layer /ˈhɪdən ˈleɪər/
**n.** 隐藏层 *Hidden layers extract abstract representations from inputs.* (隐藏层从输入中提取抽象表示。)*Deeper networks with more hidden layers can model more complex relationships.* (具有更多隐藏层的更深网络可以模型化更复杂的关系。)
▸ 搭配: hidden layer / hidden neuron / hidden representation
▸ 同义: intermediate layer | 反义: input/output layer
▸ 相关术语: neural network, layer, depth

### 73. inception /ɪnˈsɛpʃən/
**n.** Inception模块 *Inception modules use parallel branches with different kernel sizes.* (Inception模块使用具有不同核大小的平行分支。)*GoogLeNet stacks Inception modules to build efficient deep networks.* (GoogLeNet堆叠Inception模块以构建高效的深层网络。)
▸ 搭配: inception module / inception layer / inception architecture
▸ 同义: parallel branch module | 反义: —
▸ 相关术语: CNN, convolution, multi-scale, GoogLeNet

### 74. input layer /ˈɪnpʊt ˈleɪər/
**n.** 输入层 *The input layer receives raw data and feeds it to hidden layers.* (输入层接收原始数据并将其馈送到隐藏层。)*Input layer size must match the dimensionality of input features.* (输入层大小必须与输入特征的维数匹配。)
▸ 搭配: input layer size / input layer neuron / input layer dimension
▸ 同义: input node | 反义: output layer
▸ 相关术语: layer, neural network, feature

### 75. kernel /ˈkɜːrnəl/
**n.** 卷积核 *Kernel size determines receptive field of convolutional operations.* (核大小确定卷积操作的感受野。)*Learned kernels detect increasingly complex patterns in deeper layers.* (学习的核在更深的层中检测越来越复杂的模式。)
▸ 搭配: kernel size / kernel weight / kernel learning
▸ 同义: filter, weight matrix | 反义: —
▸ 相关术语: filter, convolution, CNN, stride

### 76. layer /ˈleɪər/
**n.** 层 *Neural networks stack layers to build hierarchical representations.* (神经网络堆叠层以构建分层表示。)*Layer normalization stabilizes training for transformer models.* (层归一化稳定transformer模型的训练。)
▸ 搭配: layer normalization / layer stacking / layer depth
▸ 同义: level | 反义: —
▸ 相关术语: neural network, neuron, depth, architecture

### 77. layer normalization /ˈleɪər ˌnɔːrməlaɪˈzeɪʃən/
**n.** 层归一化 *Layer normalization normalizes across features instead of batch samples.* (层归一化在特征间进行规范化而不是批样本。)*Layer normalization is more suitable for transformers than batch normalization.* (层归一化比批量归一化更适合transformer。)
▸ 搭配: layer normalization / layer norm / feature normalization
▸ 同义: normalization | 反义: batch normalization
▸ 相关术语: batch normalization, normalization, transformer

### 78. LSTM /ˌɛl ɛs ˈtiː ɛm/
**n.** 长短期记忆网络 *LSTM cells maintain information across long sequences through gates.* (LSTM单元通过门在长序列上维持信息。)*LSTM solves vanishing gradient problems in traditional RNNs.* (LSTM解决了传统RNN中的梯度消失问题。)
▸ 搭配: LSTM layer / LSTM unit / LSTM cell
▸ 同义: long short-term memory | 反义: vanilla RNN
▸ 相关术语: RNN, GRU, gating mechanism, recurrent

### 79. max pooling /mæks ˈpuːlɪŋ/
**n.** 最大池化 *Max pooling selects the maximum value from local regions.* (最大池化从局部区域选择最大值。)*Max pooling reduces spatial dimensions while preserving important features.* (最大池化降低空间维度同时保留重要特征。)
▸ 搭配: max pooling layer / max pooling operation / average pooling
▸ 同义: subsampling | 反义: average pooling
▸ 相关术语: pooling, CNN, feature reduction

### 80. momentum /məˈmɛntəm/
**n.** 动量 *Momentum accelerates gradient descent in consistent directions.* (动量在一致的方向上加速梯度下降。)*Nesterov momentum improves convergence by looking ahead one step.* (Nesterov动量通过向前看一步改进收敛。)
▸ 搭配: momentum optimizer / momentum parameter / momentum coefficient
▸ 同义: accelerated gradient | 反义: vanilla gradient descent
▸ 相关术语: gradient descent, Adam, SGD, optimization

### 81. multi-head attention /ˌmʌltɪ hɛd əˈtenʃən/
**n.** 多头注意力 *Multi-head attention allows the model to attend to different representation subspaces.* (多头注意力允许模型关注不同的表示子空间。)*Multiple attention heads capture different types of relationships between tokens.* (多个注意力头捕获token之间的不同类型关系。)
▸ 搭配: multi-head attention / multi-head self-attention / attention head
▸ 同义: parallel attention | 反义: single-head attention
▸ 相关术语: attention, self-attention, transformer

### 82. neural network /ˈnjʊrəl ˈnɛtwɜːrk/
**n.** 神经网络 *Neural networks learn through interconnected layers of neurons.* (神经网络通过相互连接的神经元层学习。)*Deep neural networks with many layers enable learning of complex patterns.* (具有许多层的深层神经网络能够学习复杂模式。)
▸ 搭配: neural network architecture / neural network training / neural network layer
▸ 同义: artificial neural network | 反义: —
▸ 相关术语: deep learning, layer, neuron, architecture

### 83. output layer /ˈaʊtpʊt ˈleɪər/
**n.** 输出层 *The output layer produces final predictions for the task.* (输出层为任务生成最终预测。)*Output layer activation depends on task type: softmax for classification, linear for regression.* (输出层激活取决于任务类型：分类的softmax，回归的线性。)
▸ 搭配: output layer neuron / output layer activation / output layer size
▸ 同义: prediction layer | 反义: input layer
▸ 相关术语: layer, neural network, activation function

### 84. padding /ˈpædɪŋ/
**n.** 填充 *Padding surrounds input with zeros to maintain spatial dimensions.* (填充用零包围输入以保持空间维度。)*Same padding keeps output size equal to input size.* (相同的填充使输出大小等于输入大小。)
▸ 搭配: padding size / same padding / valid padding
▸ 同义: zero padding | 反义: valid padding
▸ 相关术语: convolution, stride, receptive field

### 85. pooling /ˈpuːlɪŋ/
**n.** 池化 *Pooling reduces spatial dimensions while preserving important features.* (池化降低空间维度同时保留重要特征。)*Average pooling computes mean values in local regions.* (平均池化在局部区域计算平均值。)
▸ 搭配: pooling layer / pooling operation / pooling size
▸ 同义: subsampling | 反义: upsampling
▸ 相关术语: max pooling, average pooling, CNN

### 86. positional encoding /pəˈzɪʃənəl ɪnˈkoʊdɪŋ/
**n.** 位置编码 *Positional encoding injects position information into token embeddings.* (位置编码将位置信息注入到token嵌入中。)*Sinusoidal positional encoding allows transformers to process variable-length sequences.* (正弦位置编码允许transformers处理可变长度序列。)
▸ 搭配: positional encoding / position embedding / absolute position
▸ 同义: position information | 反义: —
▸ 相关术语: embedding, transformer, token, self-attention

### 87. pre-training /ˌpriːˈtreɪnɪŋ/
**n.** 预训练 *Pre-training on large corpora learns general language representations.* (在大型语料库上的预训练学习通用语言表示。)*Pre-trained models like GPT achieve strong downstream task performance.* (像GPT这样的预训练模型实现强大的下游任务性能。)
▸ 搭配: pre-training process / pre-training data / pre-trained model
▸ 同义: unsupervised training | 反义: fine-tuning
▸ 相关术语: fine-tuning, transfer learning, language model

### 88. R-CNN /ˌɑːr ˈsiː ɛn ɛn/
**n.** 区域卷积神经网络 *R-CNN generates region proposals before extracting features.* (R-CNN在提取特征之前生成区域提议。)*Faster R-CNN achieves real-time object detection with anchor-based proposals.* (Faster R-CNN通过基于锚的提议实现实时目标检测。)
▸ 搭配: R-CNN architecture / faster R-CNN / region proposal
▸ 同义: region-based CNN | 反义: single-shot detector
▸ 相关术语: object detection, CNN, region proposal, anchor

### 89. receptive field /rɪˈsɛptɪv fiːld/
**n.** 感受野 *Receptive field determines how much of the input each neuron sees.* (感受野确定每个神经元看到多少输入。)*Larger receptive fields capture more context but require more computation.* (较大的感受野捕获更多上下文但需要更多计算。)
▸ 搭配: receptive field size / effective receptive field / receptive field expansion
▸ 同义: context window | 反义: —
▸ 相关术语: convolution, kernel size, stride, context

### 90. recurrent /rɪˈkɜːrənt/
**n.** 循环的 *Recurrent networks process sequences by maintaining hidden state.* (循环网络通过维持隐藏状态处理序列。)*Recurrent connections enable networks to model temporal dependencies.* (循环连接使网络能够模型化时间依赖关系。)
▸ 搭配: recurrent neural network / recurrent layer / recurrent connection
▸ 同义: sequential | 反义: feedforward
▸ 相关术语: RNN, LSTM, GRU, sequence

### 91. residual /rɪˈzɪdʒuəl/
**n.** 残差 *Residual connections allow gradients to flow directly through skip paths.* (残差连接允许梯度直接通过跳跃路径流动。)*Skip connections enable training of very deep networks.* (跳跃连接使非常深层网络的训练成为可能。)
▸ 搭配: residual connection / skip connection / residual block
▸ 同义: skip connection | 反义: —
▸ 相关术语: ResNet, skip connection, deep network

### 92. ResNet /ˈrɛzˌnɛt/
**n.** ResNet模型 *ResNet uses residual blocks to train extremely deep networks.* (ResNet使用残差块来训练非常深的网络。)*ResNet-50 is a widely-used backbone for computer vision tasks.* (ResNet-50是计算机视觉任务广泛使用的骨干网。)
▸ 搭配: ResNet architecture / residual network / ResNet-50
▸ 同义: residual network | 反义: VGG
▸ 相关术语: residual block, skip connection, deep learning

### 93. RNN /ˌɑːr ɛn ˈɛn/
**n.** 循环神经网络 *RNNs process sequential data by maintaining hidden state across time steps.* (RNN通过在时间步长上维持隐藏状态来处理序列数据。)*RNNs are commonly used for language modeling and machine translation.* (RNN通常用于语言建模和机器翻译。)
▸ 搭配: recurrent neural network / RNN layer / RNN cell
▸ 同义: recurrent neural network | 反义: feedforward network
▸ 相关术语: LSTM, GRU, sequence, time series

### 94. self-attention /ˌsɛlfəˈtenʃən/
**n.** 自注意力 *Self-attention computes attention weights between all pairs of positions.* (自注意力计算所有位置对之间的注意力权重。)*Self-attention enables modeling of long-range dependencies efficiently.* (自注意力能够有效地模型化长距离依赖。)
▸ 搭配: self-attention mechanism / self-attention weight / multi-head self-attention
▸ 同义: intra-attention | 反义: cross-attention
▸ 相关术语: attention, transformer, multi-head attention

### 95. sequence /ˈsiːkwəns/
**n.** 序列 *Sequence models process ordered data like text and time series.* (序列模型处理有序数据，如文本和时间序列。)*Sequence-to-sequence models translate between different sequence domains.* (序列到序列模型在不同序列域之间转换。)
▸ 搭配: sequence model / sequence-to-sequence / sequence length
▸ 同义: ordered data | 反义: unordered data
▸ 相关术语: RNN, LSTM, sequence-to-sequence, transformer

### 96. skip connection /skɪp kəˈnɛkʃən/
**n.** 跳跃连接 *Skip connections pass information directly across multiple layers.* (跳跃连接直接在多个层间传递信息。)*Skip connections mitigate vanishing gradient problems in deep networks.* (跳跃连接缓解深层网络中的梯度消失问题。)
▸ 搭配: skip connection / residual connection / shortcut connection
▸ 同义: residual connection, shortcut | 反义: —
▸ 相关术语: residual, ResNet, deep network

### 97. stride /straɪd/
**n.** 步长 *Stride determines how far the kernel moves at each step.* (步长确定核在每一步移动的距离。)*Larger stride values reduce output spatial dimensions faster.* (较大的步长值更快地降低输出空间维度。)
▸ 搭配: stride size / stride value / stride parameter
▸ 同义: step size | 反义: padding
▸ 相关术语: convolution, padding, kernel, receptive field

### 98. transformer /trænsˈfɔːrmər/
**n.** Transformer模型 *Transformers replace recurrence with self-attention for parallelizable processing.* (Transformer用自注意力替代循环以实现可并行化处理。)*Transformers achieve state-of-the-art performance across NLP and vision tasks.* (Transformer在NLP和视觉任务上实现最先进的性能。)
▸ 搭配: transformer model / transformer architecture / transformer encoder/decoder
▸ 同义: attention-based model | 反义: recurrent model
▸ 相关术语: self-attention, encoder, decoder, attention

### 99. U-Net /ˈjuː ˌnɛt/
**n.** U-Net模型 *U-Net is an encoder-decoder architecture widely used in segmentation.* (U-Net是一个广泛用于分割的编码器-解码器架构。)*U-Net preserves spatial information through skip connections between encoder and decoder.* (U-Net通过编码器和解码器之间的跳跃连接保留空间信息。)
▸ 搭配: U-Net architecture / U-Net segmentation / encoder-decoder structure
▸ 同义: encoder-decoder network | 反义: —
▸ 相关术语: encoder, decoder, segmentation, skip connection

### 100. vanishing gradient /ˈvænɪʃɪŋ ˈɡreɪdiənt/
**n.** 梯度消失 *Vanishing gradients slow learning in deep networks with many layers.* (梯度消失减缓具有许多层的深层网络中的学习。)*LSTM and residual networks address vanishing gradient problems.* (LSTM和残差网络解决梯度消失问题。)
▸ 搭配: vanishing gradient problem / gradient vanishing / address vanishing gradients
▸ 同义: gradient decay | 反义: exploding gradient
▸ 相关术语: exploding gradient, LSTM, residual connection, RNN


### 101. VGG /ˌviː dʒiː ˈdʒiː/
**n.** VGG模型 *VGG uses small 3×3 kernels stacked to achieve large receptive fields.* (VGG使用堆叠的小3×3核来实现大的感受野。)*VGG-16 and VGG-19 are classic CNN architectures for image classification.* (VGG-16和VGG-19是用于图像分类的经典CNN架构。)
▸ 搭配: VGG network / VGG architecture / VGG-16/19
▸ 同义: visual geometry group network | 反义: ResNet
▸ 相关术语: CNN, convolution, deep network, image classification

## 自然语言处理 (102-181)

### 102. BLEU /bluː/
**n.** BLEU评分 *BLEU measures machine translation quality by comparing n-gram overlaps.* (BLEU通过比较n-gram重叠来测量机器翻译质量。)*Higher BLEU scores indicate better translation similarity to references.* (较高的BLEU分数表示与参考的翻译相似性更好。)
▸ 搭配: BLEU score / BLEU metric / BLEU evaluation
▸ 同义: translation metric | 反义: —
▸ 相关术语: machine translation, n-gram, evaluation metric

### 103. bag of words /bæɡ əv wɜːrdz/
**n.** 词袋模型 *Bag of words ignores word order and represents text as unordered word counts.* (词袋忽略单词顺序，并将文本表示为无序单词计数。)*Bag of words is simple but loses sequential and contextual information.* (词袋简单但丢失顺序和上下文信息。)
▸ 搭配: bag of words model / bag of words representation / BoW
▸ 同义: BoW model | 反义: sequence model
▸ 相关术语: word frequency, TF-IDF, text representation

### 104. bigram /ˈbaɪɡræm/
**n.** 二元语法 *Bigrams capture relationships between consecutive pairs of words.* (二元语法捕获连续词对之间的关系。)*Bigram language models predict next word based on previous word.* (二元语言模型基于前一个单词预测下一个单词。)
▸ 搭配: bigram model / bigram frequency / bigram probability
▸ 同义: two-gram | 反义: unigram
▸ 相关术语: n-gram, trigram, language model

### 105. BLEU score /bluː skɔːr/
**n.** BLEU分数 *BLEU score evaluates translation quality quantitatively.* (BLEU分数定量评估翻译质量。)*BLEU considers unigram, bigram, trigram, and 4-gram matches.* (BLEU考虑一元、二元、三元和4元匹配。)
▸ 搭配: BLEU score / BLEU evaluation / BLEU metric
▸ 同义: translation quality metric | 反义: —
▸ 相关术语: ROUGE, machine translation, evaluation

### 106. BERT /bɜːrt/
**n.** BERT预训练模型 *BERT pre-trains using masked language modeling to understand bidirectional context.* (BERT使用掩码语言建模进行预训练以理解双向上下文。)*BERT fine-tuning achieves state-of-the-art on many NLP benchmarks.* (BERT微调在许多NLP基准上达到最先进的结果。)
▸ 搭配: BERT model / BERT embedding / BERT pre-training
▸ 同义: transformer model | 反义: —
▸ 相关术语: pre-training, fine-tuning, language model, transformer

### 107. chain of thought /tʃeɪn əv θɔːt/
**n.** 思维链 *Chain of thought prompting guides models to reason step-by-step.* (思维链提示指导模型逐步推理。)*Chain of thought improves performance on complex reasoning tasks.* (思维链改进了复杂推理任务的性能。)
▸ 搭配: chain of thought / step-by-step reasoning / reasoning chain
▸ 同义: step-by-step reasoning | 反义: direct answer
▸ 相关术语: prompt engineering, reasoning, large language model

### 108. chatbot /ˈtʃætbɑːt/
**n.** 聊天机器人 *Chatbots use NLP to understand and generate conversational responses.* (聊天机器人使用NLP来理解和生成对话响应。)*Modern chatbots like ChatGPT exhibit impressive language understanding capabilities.* (像ChatGPT这样的现代聊天机器人展示了令人印象深刻的语言理解能力。)
▸ 搭配: chatbot system / chatbot dialogue / conversational chatbot
▸ 同义: conversational agent | 反义: —
▸ 相关术语: dialogue system, NLP, language model, conversation

### 109. corpus /ˈkɔːrpəs/
**n.** 语料库 *Large corpora provide the training data for language models.* (大型语料库为语言模型提供训练数据。)*Domain-specific corpora improve model performance on specialized tasks.* (特定领域的语料库改进了专门任务上的模型性能。)
▸ 搭配: language corpus / training corpus / corpus size
▸ 同义: text collection, dataset | 反义: —
▸ 相关术语: dataset, text, language model, training data

### 110. coreference /ˌkoʊˈrɛfərəns/
**n.** 共指消解 *Coreference resolution identifies when different mentions refer to same entity.* (共指消解识别不同提及何时指代同一实体。)*Coreference chains link pronouns to their antecedent entities.* (共指链将代词链接到其先行实体。)
▸ 搭配: coreference resolution / coreference detection / coreference chain
▸ 同义: anaphora resolution | 反义: —
▸ 相关术语: dependency parsing, named entity recognition, linguistic structure

### 111. DALL-E /ˈdɑːl-i/
**n.** DALL-E模型 *DALL-E generates images from text descriptions using diffusion models.* (DALL-E使用扩散模型从文本描述生成图像。)*DALL-E 2 produces photorealistic images with fine details.* (DALL-E 2生成具有精细细节的照片级写实图像。)
▸ 搭配: DALL-E model / DALL-E generation / text-to-image
▸ 同义: image generation model | 反义: —
▸ 相关术语: diffusion model, image generation, text-to-image, multimodal

### 112. dependency parsing /dɪˈpɛndənsi ˈpɑːrsɪŋ/
**n.** 依存句法分析 *Dependency parsing identifies grammatical relationships between words.* (依存句法分析识别单词之间的语法关系。)*Dependency structures represent sentences as directed acyclic graphs.* (依存结构将句子表示为有向无环图。)
▸ 搭配: dependency parsing / dependency tree / dependency structure
▸ 同义: syntactic parsing | 反义: —
▸ 相关术语: POS tagging, constituency parsing, linguistic structure

### 113. document /ˈdɑːkjəmənt/
**n.** 文档 *Document classification assigns documents to predefined categories.* (文档分类将文档分配到预定义类别。)*Document-level analysis considers entire documents rather than individual sentences.* (文档级分析考虑整个文档而不是单个句子。)
▸ 搭配: document classification / document representation / document analysis
▸ 同义: text, passage | 反义: word
▸ 相关术语: text, document understanding, information retrieval

### 114. embedding /ɪmˈbɛdɪŋ/
**n.** 嵌入 *Word embeddings capture semantic relationships as vector distances.* (词嵌入将语义关系捕获为向量距离。)*Contextual embeddings from BERT vary depending on surrounding context.* (来自BERT的上下文嵌入根据周围上下文而变化。)
▸ 搭配: word embedding / sentence embedding / embedding layer
▸ 同义: vector representation | 反义: one-hot encoding
▸ 相关术语: word2vec, GloVe, representation learning

### 115. entity /ˈɛntɪti/
**n.** 实体 *Named entity recognition identifies entities like persons, locations, and organizations.* (命名实体识别识别人、地点和组织等实体。)*Entity linking connects extracted entities to knowledge bases.* (实体链接将提取的实体连接到知识库。)
▸ 搭配: named entity / entity recognition / entity linking
▸ 同义: mention, object | 反义: —
▸ 相关术语: NER, named entity recognition, knowledge graph

### 116. few-shot /ˌfjuː ˈʃɑːt/
**adj.** 少样本 *Few-shot learning adapts models with minimal labeled examples.* (少样本学习用最少的标记示例适配模型。)*Few-shot prompting provides only a few examples in the prompt.* (少样本提示在提示中仅提供少数示例。)
▸ 搭配: few-shot learning / few-shot prompting / few-shot adaptation
▸ 同义: low-resource learning | 反义: zero-shot, many-shot
▸ 相关术语: zero-shot, in-context learning, prompt engineering

### 117. GloVe /ɡloʊv/
**n.** GloVe词向量 *GloVe embeddings combine global co-occurrence statistics with local context.* (GloVe嵌入结合了全局共现统计和局部上下文。)*GloVe learns embeddings that capture word analogy relationships.* (GloVe学习捕获单词类比关系的嵌入。)
▸ 搭配: GloVe embedding / GloVe vector / GloVe model
▸ 同义: word embedding | 反义: Word2Vec
▸ 相关术语: Word2Vec, embedding, representation learning

### 118. GPT /ˌdʒiː piː ˈtiː/
**n.** GPT模型 *GPT uses autoregressive pre-training to generate coherent text.* (GPT使用自回归预训练来生成连贯的文本。)*GPT-4 demonstrates strong reasoning and few-shot learning capabilities.* (GPT-4展示了强大的推理和少样本学习能力。)
▸ 搭配: GPT model / GPT pre-training / GPT fine-tuning
▸ 同义: language model | 反义: —
▸ 相关术语: pre-training, language model, transformer

### 119. hallucination /ˌhæluːsɪˈneɪʃən/
**n.** 幻觉 *Hallucination occurs when models generate factually incorrect or fabricated information.* (幻觉发生在模型生成事实上不正确或虚构的信息时。)*Reducing hallucination is a key challenge in large language models.* (减少幻觉是大型语言模型中的关键挑战。)
▸ 搭配: model hallucination / hallucination problem / reduce hallucination
▸ 同义: confabulation | 反义: factual accuracy
▸ 相关术语: language model, generation, factuality, evaluation

### 120. image captioning /ˈɪmɪdʒ ˈkæpʃənɪŋ/
**n.** 图像描述生成 *Image captioning generates natural language descriptions of images.* (图像描述生成为图像生成自然语言描述。)*Image captioning combines CNN for vision and RNN/transformer for language.* (图像描述生成结合了用于视觉的CNN和用于语言的RNN/transformer。)
▸ 搭配: image captioning task / image captioning model / caption generation
▸ 同义: description generation | 反义: image understanding
▸ 相关术语: CNN, transformer, vision-language, multimodal

### 121. in-context learning /ɪnˈkɑːntɛkst ˈlɜːrnɪŋ/
**n.** 上下文学习 *In-context learning enables models to adapt via examples in prompts.* (上下文学习使模型能够通过提示中的示例进行适应。)*Large language models exhibit strong in-context learning without parameter updates.* (大型语言模型在没有参数更新的情况下展示了强大的上下文学习。)
▸ 搭配: in-context learning / in-context example / prompt-based learning
▸ 同义: prompt-based adaptation | 反义: fine-tuning
▸ 相关术语: prompt engineering, few-shot, zero-shot, large language model

### 122. information extraction /ˌɪnfərˈmeɪʃən ɪkˈstrækʃən/
**n.** 信息抽取 *Information extraction identifies and extracts structured data from unstructured text.* (信息抽取从非结构化文本中识别和提取结构化数据。)*Relation extraction identifies relationships between extracted entities.* (关系抽取识别已提取实体之间的关系。)
▸ 搭配: information extraction system / relation extraction / event extraction
▸ 同义: data extraction | 反义: —
▸ 相关术语: NER, relation extraction, knowledge graph

### 123. knowledge graph /ˈnɑːlɪdʒ ɡræf/
**n.** 知识图谱 *Knowledge graphs represent entities and relationships as interconnected networks.* (知识图谱将实体和关系表示为相互连接的网络。)*Knowledge graphs enable semantic search and recommendation systems.* (知识图谱使语义搜索和推荐系统成为可能。)
▸ 搭配: knowledge graph / knowledge base / semantic network
▸ 同义: semantic network | 反义: —
▸ 相关术语: entity, relation, information extraction, semantic

### 124. language model /ˈlæŋɡwɪdʒ ˈmɑːdəl/
**n.** 语言模型 *Language models predict next word probabilities based on context.* (语言模型根据上下文预测下一个单词的概率。)*Large language models like GPT exhibit emergent reasoning abilities.* (像GPT这样的大型语言模型展示了紧急推理能力。)
▸ 搭配: language model / language modeling / pre-trained language model
▸ 同义: neural language model | 反义: —
▸ 相关术语: NLP, pre-training, GPT, BERT

### 125. lemma /ˈlɛmə/
**n.** 引理；词根 *Lemmatization reduces words to their lemmas for normalization.* (词根化将单词简化为其引理以进行规范化。)*Multiple word forms share the same lemma.* (多个单词形式共享相同的引理。)
▸ 搭配: lemma form / lemmatization / word lemma
▸ 同义: base word | 反义: —
▸ 相关术语: lemmatization, stemming, morphology

### 126. lemmatization /ˌlɛmətɪˈzeɪʃən/
**n.** 词根化 *Lemmatization maps word forms to their canonical lemmas.* (词根化将单词形式映射到其规范引理。)*Lemmatization is more accurate than stemming but requires linguistic knowledge.* (词根化比词干化更准确，但需要语言学知识。)
▸ 搭配: lemmatization process / lemmatization rule / morphological analysis
▸ 同义: morphological analysis | 反义: stemming
▸ 相关术语: stemming, tokenization, preprocessing

### 127. machine translation /məˈʃiːn trænsˈleɪʃən/
**n.** 机器翻译 *Machine translation automatically translates text between languages.* (机器翻译自动在语言之间翻译文本。)*Neural machine translation using seq2seq models surpassed rule-based systems.* (使用seq2seq模型的神经机器翻译超越了基于规则的系统。)
▸ 搭配: machine translation system / machine translation quality / neural translation
▸ 同义: automated translation | 反义: human translation
▸ 相关术语: neural machine translation, sequence-to-sequence, transformer

### 128. morpheme /ˈmɔːrfiːm/
**n.** 语素 *Morphemes are the smallest units of meaning in language.* (语素是语言中最小的意义单位。)*Words are composed of morphemes like roots, prefixes, and suffixes.* (词由根、前缀和后缀等语素组成。)
▸ 搭配: morpheme analysis / morpheme segmentation / morphological
▸ 同义: minimal unit | 反义: —
▸ 相关术语: morphology, stemming, lemmatization

### 129. NER /ˌɛn iː ˈɑːr/
**n.** 命名实体识别 *NER identifies named entities like persons, organizations, and locations.* (NER识别人、组织和地点等命名实体。)*NER is a fundamental task for information extraction pipelines.* (NER是信息抽取管道的基本任务。)
▸ 搭配: NER task / NER model / NER system
▸ 同义: named entity recognition | 反义: —
▸ 相关术语: named entity recognition, information extraction, entity

### 130. NLP /ˌɛn ɛl ˈpiː/
**n.** 自然语言处理 *NLP enables computers to understand and generate human language.* (NLP使计算机能够理解和生成人类语言。)*NLP tasks include translation, question answering, and summarization.* (NLP任务包括翻译、问答和摘要生成。)
▸ 搭配: NLP task / NLP model / NLP application
▸ 同义: natural language processing | 反义: —
▸ 相关术语: natural language processing, text processing, language understanding

### 131. n-gram /ɛn ɡræm/
**n.** n元语法 *N-grams are sequences of n consecutive tokens from text.* (N元语法是来自文本的n个连续token的序列。)*N-gram language models estimate probability of word sequences.* (N元语言模型估计词序列的概率。)
▸ 搭配: n-gram model / n-gram frequency / bigram/trigram
▸ 同义: token sequence | 反义: —
▸ 相关术语: bigram, trigram, token, language model

### 132. ontology /ɑːnˈtɑːlədʒi/
**n.** 本体论 *Ontologies formally represent concepts and relationships in domains.* (本体论正式表示域中的概念和关系。)*Ontology-based systems enable reasoning over structured knowledge.* (基于本体的系统能够对结构化知识进行推理。)
▸ 搭配: ontology design / semantic ontology / domain ontology
▸ 同义: knowledge representation | 反义: —
▸ 相关术语: knowledge graph, semantic web, knowledge representation

### 133. perplexity /pərˈplɛksɪti/
**n.** 困惑度 *Perplexity measures how well a language model predicts test data.* (困惑度衡量语言模型对测试数据的预测能力。)*Lower perplexity indicates better language model performance.* (较低的困惑度表示更好的语言模型性能。)
▸ 搭配: language model perplexity / perplexity score / evaluation metric
▸ 同义: prediction entropy | 反义: —
▸ 相关术语: language model, evaluation metric, probability

### 134. POS tagging /ˌpiː oʊ ˈɛs ˈtæɡɪŋ/
**n.** 词性标注 *POS tagging assigns part-of-speech labels to words.* (词性标注为单词分配词性标签。)*POS tags help with parsing and semantic analysis downstream.* (词性标签有助于下游的句法分析和语义分析。)
▸ 搭配: POS tagging / part-of-speech tagging / POS tag
▸ 同义: part-of-speech labeling | 反义: —
▸ 相关术语: part-of-speech, parsing, linguistic feature

### 135. pragmatic /præɡˈmætɪk/
**adj.** 语用的 *Pragmatic analysis considers context and speaker intent.* (语用分析考虑上下文和说话者意图。)*Pragmatics includes implicature and presupposition understanding.* (语用学包括含意和前设理解。)
▸ 搭配: pragmatic meaning / pragmatic analysis / pragmatic interpretation
▸ 同义: contextual | 反义: literal
▸ 相关术语: semantic, syntactic, context, discourse

### 136. prompt /prɑːmpt/
**n.** 提示 *Prompts guide language models to perform specific tasks.* (提示指导语言模型执行特定任务。)*Well-designed prompts significantly improve model performance.* (设计精良的提示显著改进了模型性能。)
▸ 搭配: prompt engineering / prompt design / prompt template
▸ 同义: instruction, query | 反义: —
▸ 相关术语: prompt engineering, few-shot, in-context learning

### 137. prompt engineering /prɑːmpt ˌɛndʒɪˈnɪərɪŋ/
**n.** 提示工程 *Prompt engineering optimizes instructions to elicit desired model behavior.* (提示工程优化指令以引发所需的模型行为。)*Effective prompt engineering can unlock new capabilities in large language models.* (有效的提示工程可以解锁大型语言模型中的新功能。)
▸ 搭配: prompt engineering technique / prompt engineering strategy / prompt optimization
▸ 同义: instruction optimization | 反义: —
▸ 相关术语: prompt, in-context learning, few-shot, large language model

### 138. question answering /ˈkwɛstʃən ˈænsərɪŋ/
**n.** 问答 *Question answering systems automatically answer user queries from documents.* (问答系统自动从文档中回答用户查询。)*Machine reading comprehension requires understanding passage content and question intent.* (机器阅读理解需要理解段落内容和问题意图。)
▸ 搭配: question answering task / QA system / machine reading comprehension
▸ 同义: QA, information retrieval | 反义: —
▸ 相关术语: reading comprehension, information retrieval, NLP

### 139. relation /rɪˈleɪʃən/
**n.** 关系 *Relation extraction identifies relationships between entity pairs.* (关系抽取识别实体对之间的关系。)*Semantic relations like "located-in" and "works-for" are commonly extracted.* (通常提取"located-in"和"works-for"等语义关系。)
▸ 搭配: relation extraction / semantic relation / entity relation
▸ 同义: semantic relationship | 反义: —
▸ 相关术语: entity, information extraction, knowledge graph

### 140. ROUGE /ruːdʒ/
**n.** ROUGE评分 *ROUGE evaluates summarization by comparing n-gram overlaps with references.* (ROUGE通过比较与参考的n-gram重叠来评估摘要。)*ROUGE-L variant measures longest common subsequence similarity.* (ROUGE-L变体测量最长公共子序列相似性。)
▸ 搭配: ROUGE score / ROUGE metric / ROUGE evaluation
▸ 同义: summarization metric | 反义: —
▸ 相关术语: summarization, evaluation metric, BLEU

### 141. semantic /səˈmæntɪk/
**adj.** 语义的 *Semantic parsing converts text to formal meaning representations.* (语义解析将文本转换为正式意义表示。)*Semantic similarity measures meaning equivalence between texts.* (语义相似性测量文本之间的意义等价性。)
▸ 搭配: semantic analysis / semantic similarity / semantic role
▸ 同义: meaning-based | 反义: syntactic
▸ 相关术语: semantic role labeling, semantic parsing, linguistic

### 142. semantic role labeling /səˈmæntɪk roʊl ˈleɪbəlɪŋ/
**n.** 语义角色标注 *Semantic role labeling identifies who did what to whom in sentences.* (语义角色标注识别句子中谁对谁做了什么。)*SRL extracts arguments like agent, patient, and recipient.* (SRL提取代理、患者和接收者等论元。)
▸ 搭配: semantic role labeling / semantic argument / predicate-argument
▸ 同义: argument structure analysis | 反义: —
▸ 相关术语: semantic parsing, dependency parsing, linguistic structure

### 143. sentiment analysis /ˈsɛntɪmənt əˈnæləsɪs/
**n.** 情感分析 *Sentiment analysis determines emotional tone of text.* (情感分析确定文本的情感基调。)*Aspect-based sentiment analysis identifies opinions about specific aspects.* (基于方面的情感分析识别对特定方面的观点。)
▸ 搭配: sentiment analysis task / sentiment classification / opinion mining
▸ 同义: opinion mining | 反义: —
▸ 相关术语: text classification, NLP, sentiment

### 144. stemming /ˈstɛmɪŋ/
**n.** 词干化 *Stemming reduces words to common stems by removing affixes.* (词干化通过删除仿射删除将单词简化为常见词干。)*Stemming is faster but less accurate than lemmatization.* (词干化比词根化更快但准确性更低。)
▸ 搭配: stemming algorithm / stemming rule / Porter stemmer
▸ 同义: affix removal | 反义: lemmatization
▸ 相关术语: lemmatization, tokenization, preprocessing

### 145. stop word /stɑːp wɜːrd/
**n.** 停用词 *Stop words like "the" and "is" are often removed in preprocessing.* (在预处理中通常删除诸如"the"和"is"之类的停用词。)*Removing stop words reduces vocabulary size and noise.* (删除停用词可以减少词汇量和噪声。)
▸ 搭配: stop word removal / stop word list / common stop words
▸ 同义: function word | 反义: content word
▸ 相关术语: tokenization, preprocessing, text normalization

### 146. summarization /ˌsʌmərəlaɪˈzeɪʃən/
**n.** 文本摘要 *Summarization produces shortened versions capturing key information.* (摘要生成捕获关键信息的缩短版本。)*Abstractive summarization generates new text rather than selecting sentences.* (抽象摘要生成新文本而不是选择句子。)
▸ 搭配: summarization task / summarization model / abstractive/extractive summarization
▸ 同义: text condensation | 反义: expansion
▸ 相关术语: text generation, NLP, machine translation

### 147. syntactic /sɪnˈtæktɪk/
**adj.** 句法的 *Syntactic parsing identifies grammatical structures in sentences.* (句法分析识别句子中的语法结构。)*Syntactic knowledge helps downstream semantic understanding.* (句法知识有助于下游语义理解。)
▸ 搭配: syntactic analysis / syntactic structure / syntactic parsing
▸ 同义: grammar-based | 反义: semantic
▸ 相关术语: dependency parsing, constituency parsing, linguistic

### 148. text classification /tɛkst ˌklæsɪfɪˈkeɪʃən/
**n.** 文本分类 *Text classification assigns documents to predefined categories.* (文本分类将文档分配到预定义类别。)*Neural text classifiers using embeddings outperform traditional bag-of-words methods.* (使用嵌入的神经文本分类器优于传统词袋方法。)
▸ 搭配: text classification task / text classifier / document classification
▸ 同义: document categorization | 反义: document generation
▸ 相关术语: sentiment analysis, NLP, classification model

### 149. TF-IDF /ˌtiː ɛf ˈaɪ diː ɛf/
**n.** TF-IDF算法 *TF-IDF weights terms by frequency and inverse document frequency.* (TF-IDF按频率和反向文档频率对术语进行加权。)*TF-IDF is useful for information retrieval and text similarity.* (TF-IDF对于信息检索和文本相似性很有用。)
▸ 搭配: TF-IDF score / TF-IDF weighting / TF-IDF vector
▸ 同义: term weighting | 反义: equal weighting
▸ 相关术语: information retrieval, text representation, bag of words

### 150. token /ˈtoʊkən/
**n.** 标记 *Tokens are atomic units that text is split into for processing.* (标记是文本分割成的用于处理的原子单位。)*Tokenization strategies differ between character, word, and subword tokens.* (符号化策略在字符、词和子词标记之间有所不同。)
▸ 搭配: token sequence / tokenization / token embedding
▸ 同义: unit, segment | 反义: —
▸ 相关术语: tokenization, vocabulary, embedding

### 151. tokenization /ˌtoʊkənaɪˈzeɪʃən/
**n.** 分词 *Tokenization splits text into tokens for model processing.* (分词将文本分割成标记以供模型处理。)*Byte-pair encoding tokenization learns merge operations iteratively.* (字节对编码分词迭代学习合并操作。)
▸ 搭配: tokenization method / tokenization strategy / word tokenization
▸ 同义: segmentation | 反义: concatenation
▸ 相关术语: token, vocabulary, preprocessing

### 152. transformer /trænsˈfɔːrmər/
**n.** Transformer模型 *Transformers use self-attention instead of recurrence for NLP tasks.* (Transformer在NLP任务中使用自注意力而不是循环。)*Transformer architecture enables parallel processing of sequences.* (Transformer架构使序列的并行处理成为可能。)
▸ 搭配: transformer model / transformer architecture / transformer encoder/decoder
▸ 同义: attention-based model | 反义: RNN
▸ 相关术语: self-attention, encoder, decoder, BERT, GPT

### 153. trigram /ˈtraɪɡræm/
**n.** 三元语法 *Trigrams capture relationships between three consecutive words.* (三元语法捕获三个连续单词之间的关系。)*Trigram language models predict next word based on two previous words.* (三元语言模型基于两个前面的单词预测下一个单词。)
▸ 搭配: trigram model / trigram frequency / trigram probability
▸ 同义: three-gram | 反义: unigram, bigram
▸ 相关术语: n-gram, bigram, language model

### 154. triple /ˈtrɪpəl/
**n.** 三元组 *Triples represent knowledge as subject-predicate-object relationships.* (三元组将知识表示为主语-谓语-宾语关系。)*Knowledge graphs store information as triples for structured representation.* (知识图谱将信息存储为三元组以进行结构化表示。)
▸ 搭配: RDF triple / knowledge triple / subject-predicate-object
▸ 同义: relationship tuple | 反义: —
▸ 相关术语: knowledge graph, entity, relation, ontology

### 155. vocabulary /voʊˈkæbjəˌlɛri/
**n.** 词汇表 *Vocabulary size affects model parameters and computational efficiency.* (词汇表大小影响模型参数和计算效率。)*Subword vocabularies using BPE handle out-of-vocabulary words efficiently.* (使用BPE的子词词汇表有效处理词汇外词。)
▸ 搭配: vocabulary size / vocabulary building / vocabulary token
▸ 同义: lexicon, word list | 反义: —
▸ 相关术语: tokenization, token, language model

### 156. virtual assistant /ˈvɜːrtʃuəl əˈsɪstənt/
**n.** 虚拟助手 *Virtual assistants use NLP to understand and respond to voice commands.* (虚拟助手使用NLP来理解和响应语音命令。)*Conversational virtual assistants maintain context across multiple turns.* (对话虚拟助手在多个轮次中维持上下文。)
▸ 搭配: virtual assistant system / voice assistant / conversational assistant
▸ 同义: conversational AI | 反义: —
▸ 相关术语: chatbot, dialogue system, NLP, conversational AI

### 157. Word2Vec /ˈwɜːrd ˈtuː vɛk/
**n.** Word2Vec模型 *Word2Vec learns word embeddings via skip-gram or CBOW architectures.* (Word2Vec通过skip-gram或CBOW架构学习词嵌入。)*Word2Vec embeddings capture semantic relationships like king - man + woman = queen.* (Word2Vec嵌入捕获语义关系，如king - man + woman = queen。)
▸ 搭配: Word2Vec embedding / Word2Vec model / skip-gram
▸ 同义: word embedding | 反义: —
▸ 相关术语: embedding, GloVe, representation learning, semantic

## 计算机视觉 (158-217)

### 158. anchor /ˈæŋkər/
**n.** 锚点 *Anchor boxes in object detection predict offsets from predefined shapes.* (目标检测中的锚点框预测与预定义形状的偏移。)*Multi-scale anchors capture objects of different sizes.* (多尺度锚点捕获不同大小的对象。)
▸ 搭配: anchor box / anchor-based detection / anchor shape
▸ 同义: reference box | 反义: anchor-free
▸ 相关术语: object detection, bounding box, YOLO, R-CNN

### 159. average pooling /ˈævərɪdʒ ˈpuːlɪŋ/
**n.** 平均池化 *Average pooling computes mean values in local regions.* (平均池化在局部区域计算平均值。)*Average pooling is smoother than max pooling for feature aggregation.* (平均池化对于特征聚合比最大池化更平滑。)
▸ 搭配: average pooling layer / pooling operation / global average pooling
▸ 同义: mean pooling | 反义: max pooling
▸ 相关术语: pooling, CNN, max pooling

### 160. bounding box /ˈbaʊndɪŋ bɑːks/
**n.** 边界框 *Bounding boxes specify rectangular regions containing detected objects.* (边界框指定包含检测到的对象的矩形区域。)*Bounding box regression refines predicted box coordinates.* (边界框回归细化预测的框坐标。)
▸ 搭配: bounding box / bbox annotation / box coordinate
▸ 同义: detection rectangle | 反义: —
▸ 相关术语: object detection, anchor, IoU, YOLO

### 161. channel /ˈtʃænəl/
**n.** 通道 *Color images have three channels: red, green, and blue.* (彩色图像有三个通道：红、绿、蓝。)*Feature maps in CNNs have many channels representing different features.* (CNN中的特征图有许多通道代表不同的特征。)
▸ 搭配: color channel / RGB channel / feature channel
▸ 同义: color component | 反义: grayscale
▸ 相关术语: image, RGB, CNN, feature map

### 162. color jitter /ˈkʌlər ˈdʒɪtər/
**n.** 颜色抖动 *Color jitter augments images by randomly changing brightness, contrast, and hue.* (颜色抖动通过随机改变亮度、对比度和色调来增强图像。)*Color jitter helps models generalize across different lighting conditions.* (颜色抖动帮助模型在不同照明条件下泛化。)
▸ 搭配: color jitter augmentation / jitter parameter / color transformation
▸ 同义: color perturbation | 反义: original color
▸ 相关术语: data augmentation, image transformation, regularization

### 163. CLIP /klɪp/
**n.** CLIP模型 *CLIP learns vision-language representations via contrastive learning.* (CLIP通过对比学习学习视觉-语言表示。)*CLIP enables zero-shot image classification using natural language descriptions.* (CLIP使用自然语言描述实现零样本图像分类。)
▸ 搭配: CLIP model / CLIP vision-language / contrastive learning
▸ 同义: vision-language model | 反义: —
▸ 相关术语: contrastive learning, vision-language, multimodal

### 164. COMP vision /kəmˈpjuːtər ˈvɪʒən/
**n.** 计算机视觉 *Computer vision enables machines to interpret and understand images.* (计算机视觉使机器能够解释和理解图像。)*Deep learning revolutionized computer vision performance.* (深度学习彻底改变了计算机视觉性能。)
▸ 搭配: computer vision task / vision model / vision system
▸ 同义: image understanding | 反义: —
▸ 相关术语: image classification, object detection, semantic segmentation

### 165. contrastive learning /ˈkɑːntræstɪv ˈlɜːrnɪŋ/
**n.** 对比学习 *Contrastive learning learns representations by comparing similar and dissimilar pairs.* (对比学习通过比较相似和不相似对来学习表示。)*SimCLR uses contrastive loss for self-supervised visual learning.* (SimCLR为自监督视觉学习使用对比损失。)
▸ 搭配: contrastive learning / contrastive loss / similarity learning
▸ 同义: similarity learning | 反义: —
▸ 相关术语: self-supervised learning, representation learning, CLIP

### 166. crop /krɑːp/
**n.** 裁剪 *Cropping removes regions from image borders.* (裁剪从图像边界移除区域。)*Random cropping is a standard data augmentation technique.* (随机裁剪是标准的数据增强技术。)
▸ 搭配: random crop / crop augmentation / center crop
▸ 同义: image cropping | 反义: padding
▸ 相关术语: data augmentation, image transformation

### 167. data augmentation /ˈdeɪtə ˌɔːɡmɛnˈteɪʃən/
**n.** 数据增强 *Data augmentation artificially expands datasets through transformations.* (数据增强通过变换人为地扩展数据集。)*Data augmentation improves model robustness and generalization.* (数据增强改进了模型鲁棒性和泛化能力。)
▸ 搭配: data augmentation technique / image augmentation / augmentation strategy
▸ 同义: synthetic data generation | 反义: —
▸ 相关术语: image transformation, flip, rotation, crop

### 168. deepfake /ˈdiːpˌfeɪk/
**n.** 深度伪造 *Deepfakes synthesize realistic-looking but fake videos using deep learning.* (深度伪造使用深度学习合成看起来逼真但虚假的视频。)*Deepfakes raise ethical concerns about misinformation and identity theft.* (深度伪造引发了关于错误信息和身份盗窃的伦理问题。)
▸ 搭配: deepfake detection / deepfake video / synthetic media
▸ 同义: synthetic face | 反义: authentic video
▸ 相关术语: GAN, image generation, video synthesis

### 169. denoising /diːˈnɔɪzɪŋ/
**n.** 去噪 *Image denoising removes noise while preserving edges and details.* (图像去噪在保留边缘和细节的同时去除噪声。)*Denoising autoencoders learn to remove corrupted input noise.* (去噪自编码器学习删除损坏的输入噪声。)
▸ 搭配: image denoising / denoising network / noise removal
▸ 同义: noise reduction | 反义: noise addition
▸ 相关术语: image restoration, denoising autoencoder, image enhancement

### 170. depth estimation /dɛpθ ˌɛstɪˈmeɪʃən/
**n.** 深度估计 *Depth estimation predicts per-pixel distance from camera.* (深度估计预测从摄像机的每像素距离。)*Monocular depth estimation infers 3D structure from single images.* (单目深度估计从单个图像推断3D结构。)
▸ 搭配: depth prediction / depth map / monocular depth estimation
▸ 同义: distance prediction | 反义: 2D analysis
▸ 相关术语: 3D reconstruction, stereo vision, point cloud

### 171. flip /flɪp/
**n.** 翻转 *Horizontal flip augments images by mirroring across vertical axis.* (水平翻转通过沿垂直轴镜像来增强图像。)*Random flipping prevents models from learning spurious orientation biases.* (随机翻转防止模型学习虚假的方向偏见。)
▸ 搭配: horizontal flip / vertical flip / flip augmentation
▸ 同义: image mirroring | 反义: —
▸ 相关术语: data augmentation, image transformation

### 172. grayscale /ˈɡreɪskeɪl/
**n.** 灰度 *Grayscale images contain single channel representing intensity.* (灰度图像包含代表强度的单个通道。)*Converting to grayscale reduces data and computational requirements.* (转换为灰度可以减少数据和计算要求。)
▸ 搭配: grayscale image / grayscale conversion / single channel
▸ 同义: black and white | 反义: color, RGB
▸ 相关术语: channel, RGB, image format

### 173. image generation /ˈɪmɪdʒ ˌdʒɛnəˈreɪʃən/
**n.** 图像生成 *Image generation creates new images from scratch or conditional inputs.* (图像生成从头开始或从条件输入创建新图像。)*Generative models like GANs and diffusion models produce high-quality images.* (像GAN和扩散模型这样的生成模型生成高质量的图像。)
▸ 搭配: image generation model / generative model / conditional generation
▸ 同义: synthesis | 反义: image analysis
▸ 相关术语: GAN, diffusion model, generative model

### 174. image restoration /ˈɪmɪdʒ rɪˈstɔːreɪʃən/
**n.** 图像恢复 *Image restoration recovers high-quality images from degraded inputs.* (图像恢复从降质输入恢复高质量图像。)*Super-resolution, denoising, and inpainting are restoration tasks.* (超分辨率、去噪和修复是恢复任务。)
▸ 搭配: image restoration network / restoration quality / restoration task
▸ 同义: image enhancement | 反义: image degradation
▸ 相关术语: super resolution, denoising, inpainting, image enhancement

### 175. inpainting /ɪnˈpeɪntɪŋ/
**n.** 图像修复 *Inpainting reconstructs missing image regions using surrounding context.* (修复使用周围上下文重建缺失的图像区域。)*Generative inpainting models fill holes with semantically consistent content.* (生成修复模型用语义一致的内容填充孔。)
▸ 搭配: image inpainting / inpainting network / region filling
▸ 同义: image completion | 反义: —
▸ 相关术语: image restoration, generative model, context restoration

### 176. instance segmentation /ˈɪnstəns ˌsɛɡmɛnˈteɪʃən/
**n.** 实例分割 *Instance segmentation identifies and segments individual object instances.* (实例分割识别和分割各个对象实例。)*Mask R-CNN extends object detection with per-instance segmentation masks.* (Mask R-CNN使用每实例分割掩码扩展对象检测。)
▸ 搭配: instance segmentation / instance mask / object segmentation
▸ 同义: object-level segmentation | 反义: semantic segmentation
▸ 相关术语: semantic segmentation, object detection, Mask R-CNN

### 177. IoU /ˌaɪ oʊ ˈjuː/
**n.** IoU交并比 *IoU measures overlap between predicted and ground truth bounding boxes.* (IoU测量预测和真实边界框之间的重叠。)*Higher IoU thresholds stricter require more accurate predictions.* (更高的IoU阈值更严格需要更准确的预测。)
▸ 搭配: IoU score / IoU metric / Jaccard index
▸ 同义: intersection over union | 反义: —
▸ 相关术语: bounding box, object detection, evaluation metric

### 178. NMS /ˌɛn ɛm ˈɛs/
**n.** 非极大值抑制 *NMS removes duplicate detections by suppressing overlapping boxes.* (NMS通过抑制重叠框来移除重复检测。)*NMS post-processing improves detection quality.* (NMS后处理改进了检测质量。)
▸ 搭配: non-maximum suppression / NMS post-processing / NMS threshold
▸ 同义: duplicate suppression | 反义: —
▸ 相关术语: object detection, bounding box, post-processing

### 179. normalization /ˌnɔːrməlaɪˈzeɪʃən/
**n.** 归一化 *Normalization rescales pixel values to standard ranges.* (归一化将像素值重新缩放到标准范围。)*ImageNet normalization uses mean and standard deviation statistics.* (ImageNet归一化使用均值和标准差统计。)
▸ 搭配: image normalization / feature normalization / pixel normalization
▸ 同义: standardization, scaling | 反义: denormalization
▸ 相关术语: standardization, preprocessing, image normalization

### 180. object detection /ˈɑːbdʒɛkt dɪˈtɛkʃən/
**n.** 目标检测 *Object detection locates and classifies objects in images.* (目标检测定位和分类图像中的对象。)*YOLO achieves real-time object detection with single-shot prediction.* (YOLO通过单镜头预测实现实时目标检测。)
▸ 搭配: object detection model / detection network / real-time detection
▸ 同义: object localization | 反义: image classification
▸ 相关术语: bounding box, classification, localization, YOLO

### 181. OCR /ˌoʊ siː ˈɑːr/
**n.** 光学字符识别 *OCR extracts text from images and documents.* (OCR从图像和文档中提取文本。)*End-to-end OCR systems combine character detection and recognition.* (端到端OCR系统结合字符检测和识别。)
▸ 搭配: OCR system / character recognition / text extraction
▸ 同义: optical character recognition | 反义: —
▸ 相关术语: character recognition, text detection, document analysis

### 182. optical flow /ˈɑːptɪkəl floʊ/
**n.** 光流 *Optical flow estimates pixel motion between consecutive frames.* (光流估计连续帧之间的像素运动。)*Optical flow is useful for video analysis and motion estimation.* (光流对视频分析和运动估计很有用。)
▸ 搭配: optical flow / motion flow / flow estimation
▸ 同义: motion estimation | 反义: static motion
▸ 相关术语: video analysis, motion estimation, temporal analysis

### 183. patch /pætʃ/
**n.** 图像块 *Vision transformers divide images into non-overlapping patches.* (视觉transformer将图像分成不重叠的块。)*Image patches are embedded and processed sequentially by transformers.* (图像块被transformer按顺序嵌入和处理。)
▸ 搭配: image patch / patch embedding / patch size
▸ 同义: image tile | 反义: —
▸ 相关术语: vision transformer, ViT, embedding

### 184. pixel /ˈpɪksəl/
**n.** 像素 *Pixels are the smallest units of digital images.* (像素是数字图像的最小单位。)*Image resolution measures the number of pixels per unit area.* (图像分辨率测量每单位面积的像素数。)
▸ 搭配: pixel value / pixel-wise / pixel coordinate
▸ 同义: picture element | 反义: —
▸ 相关术语: image, resolution, color, channel

### 185. point cloud /pɔɪnt klaʊd/
**n.** 点云 *Point clouds represent 3D scenes as collections of points.* (点云将3D场景表示为点的集合。)*Point cloud processing enables 3D understanding and reconstruction.* (点云处理使3D理解和重建成为可能。)
▸ 搭配: 3D point cloud / point cloud data / point processing
▸ 同义: 3D point set | 反义: 2D image
▸ 相关术语: 3D reconstruction, depth estimation, 3D analysis

### 186. pose estimation /poʊz ˌɛstɪˈmeɪʃən/
**n.** 位姿估计 *Pose estimation predicts positions and orientations of objects or humans.* (位姿估计预测对象或人的位置和方向。)*Keypoint detection localizes body joints for human pose estimation.* (关键点检测定位人体关节以进行人体位姿估计。)
▸ 搭配: human pose estimation / object pose / keypoint detection
▸ 同义: orientation prediction | 反义: —
▸ 相关术语: keypoint detection, skeleton detection, human analysis

### 187. resolution /ˌrɛzəˈluːʃən/
**n.** 分辨率 *Image resolution specifies width and height in pixels.* (图像分辨率以像素指定宽度和高度。)*Higher resolution images contain more detail but require more computation.* (更高分辨率的图像包含更多细节但需要更多计算。)
▸ 搭配: image resolution / spatial resolution / pixel resolution
▸ 同义: image size | 反义: low resolution
▸ 相关术语: pixel, image, dimensions

### 188. RGB /ˌɑːr dʒiː ˈbiː/
**n.** RGB颜色空间 *RGB images represent colors as red, green, and blue channels.* (RGB图像将颜色表示为红、绿、蓝通道。)*RGB is the standard color space for digital images.* (RGB是数字图像的标准颜色空间。)
▸ 搭配: RGB image / RGB channel / RGB color
▸ 同义: color image | 反义: grayscale
▸ 相关术语: channel, color, image format

### 189. rotation /roʊˈteɪʃən/
**n.** 旋转 *Rotation augmentation rotates images to increase data diversity.* (旋转增强通过旋转图像来增加数据多样性。)*Random rotations prevent models from learning specific orientations.* (随机旋转防止模型学习特定的方向。)
▸ 搭配: image rotation / rotation angle / rotation augmentation
▸ 同义: image transformation | 反义: —
▸ 相关术语: data augmentation, image transformation

### 190. scale /skeɪl/
**n.** 尺度 *Scaling augmentation changes image size for data diversity.* (缩放增强改变图像大小以增加数据多样性。)*Multi-scale processing captures features at different resolutions.* (多尺度处理在不同分辨率处捕获特征。)
▸ 搭配: image scaling / scale augmentation / multi-scale
▸ 同义: resize, resample | 反义: —
▸ 相关术语: data augmentation, image transformation, pyramid

### 191. scene understanding /siːn ˌʌndərˈstændɪŋ/
**n.** 场景理解 *Scene understanding infers semantic relationships among objects.* (场景理解推断对象之间的语义关系。)*Scene graphs represent objects and their spatial-semantic relationships.* (场景图表示对象及其空间-语义关系。)
▸ 搭配: scene understanding / scene analysis / scene interpretation
▸ 同义: scene analysis | 反义: —
▸ 相关术语: object detection, semantic understanding, scene graph

### 192. semantic segmentation /səˈmæntɪk ˌsɛɡmɛnˈteɪʃən/
**n.** 语义分割 *Semantic segmentation assigns class labels to every pixel.* (语义分割为每个像素分配类标签。)*Semantic segmentation enables pixel-level scene understanding.* (语义分割使像素级场景理解成为可能。)
▸ 搭配: semantic segmentation model / pixel-wise classification / segmentation mask
▸ 同义: pixel classification | 反义: instance segmentation
▸ 相关术语: instance segmentation, image classification, pixel-level

### 193. SSD /ˌɛs ɛs ˈdiː/
**n.** SSD检测器 *SSD uses multi-scale feature maps for object detection.* (SSD使用多尺度特征图进行目标检测。)*Single Shot MultiBox Detector predicts objects at multiple scales.* (单镜头多框检测器在多个尺度处预测对象。)
▸ 搭配: SSD network / single shot detector / multi-scale detection
▸ 同义: single-shot detector | 反义: two-stage detector
▸ 相关术语: object detection, YOLO, multi-scale, feature pyramid

### 194. standardization /ˌstændərdaɪˈzeɪʃən/
**n.** 标准化 *Standardization normalizes features to zero mean and unit variance.* (标准化将特征规范化为零均值和单位方差。)*Feature standardization accelerates neural network training.* (特征标准化加速了神经网络训练。)
▸ 搭配: feature standardization / z-score normalization / standardization formula
▸ 同义: normalization, z-score | 反义: denormalization
▸ 相关术语: normalization, preprocessing, feature scaling

### 195. stereo vision /ˈstɛrioʊ ˈvɪʒən/
**n.** 立体视觉 *Stereo vision infers depth from image pairs captured at different viewpoints.* (立体视觉从在不同视点捕获的图像对推断深度。)*Stereo matching finds corresponding pixels in stereo image pairs.* (立体匹配在立体图像对中查找对应像素。)
▸ 搭配: stereo vision / stereo pair / stereo matching
▸ 同义: binocular vision | 反义: monocular vision
▸ 相关术语: depth estimation, 3D reconstruction, disparity

### 196. style transfer /ˈstaɪl ˈtrænsfər/
**n.** 风格转换 *Style transfer applies artistic styles to images.* (风格转换将艺术风格应用于图像。)*Neural style transfer uses deep features to separate content and style.* (神经风格转换使用深度特征来分离内容和风格。)
▸ 搭配: neural style transfer / style transfer network / artistic style
▸ 同义: artistic transformation | 反义: content preservation
▸ 相关术语: image generation, CNN features, artistic filter

### 197. super resolution /ˈsuːpər ˌrɛzəˈluːʃən/
**n.** 超分辨率 *Super-resolution reconstructs high-resolution images from low-resolution inputs.* (超分辨率从低分辨率输入重建高分辨率图像。)*Generative super-resolution models produce perceptually realistic details.* (生成超分辨率模型生成感知上逼真的细节。)
▸ 搭配: super-resolution network / SR model / image upsampling
▸ 同义: image upsampling | 反义: downsampling
▸ 相关术语: image restoration, generative model, image enhancement

### 198. ViT /ˌviː aɪ ˈtiː/
**n.** 视觉Transformer *Vision Transformers treat images as sequences of patches.* (视觉Transformer将图像视为块的序列。)*ViT achieves state-of-the-art image classification with pure transformer architecture.* (ViT通过纯transformer架构实现最先进的图像分类。)
▸ 搭配: ViT model / vision transformer / patch-based transformer
▸ 同义: vision transformer | 反义: CNN
▸ 相关术语: transformer, patch, image classification, visual representation

### 199. visual question answering /ˈvɪʒuəl ˈkwɛstʃən ˈænsərɪŋ/
**n.** 视觉问答 *Visual question answering answers questions about image content.* (视觉问答回答关于图像内容的问题。)*VQA requires understanding both image and language.* (VQA需要理解图像和语言。)
▸ 搭配: visual question answering / VQA task / vision-language understanding
▸ 同义: image-based QA | 反义: text-only QA
▸ 相关术语: image understanding, question answering, multimodal

### 200. YOLO /ˈjoʊloʊ/
**n.** YOLO检测器 *YOLO predicts object bounding boxes and classes in single forward pass.* (YOLO在单个前向传递中预测对象边界框和类。)*YOLOv5 improves speed and accuracy for real-time detection.* (YOLOv5改进了实时检测的速度和准确性。)
▸ 搭配: YOLO detector / YOLO model / real-time object detection
▸ 同义: you only look once | 反义: R-CNN
▸ 相关术语: object detection, single-shot detector, real-time detection

## 强化学习 (201-240)

### 201. A3C /ˌeɪ ˈθriː ˈsiː/
**n.** 异步优势演员评论家 *A3C trains multiple agents in parallel for efficient learning.* (A3C并行训练多个代理以实现高效学习。)*Asynchronous training stabilizes learning without experience replay.* (异步训练在没有经验回放的情况下稳定学习。)
▸ 搭配: A3C algorithm / asynchronous advantage actor-critic / parallel training
▸ 同义: actor-critic method | 反义: single-agent learning
▸ 相关术语: actor-critic, policy gradient, reinforcement learning

### 202. actor-critic /ˈæktər ˈkrɪtɪk/
**n.** 演员评论家 *Actor-critic methods combine policy and value learning.* (演员评论家方法结合了策略和价值学习。)*Actor learns policy while critic evaluates action quality.* (演员学习策略而评论家评估行动质量。)
▸ 搭配: actor-critic algorithm / actor-critic architecture / policy-value
▸ 同义: hybrid RL method | 反义: pure policy gradient
▸ 相关术语: policy gradient, value function, reinforcement learning

### 203. agent /ˈeɪdʒənt/
**n.** 代理 *Agents learn to make decisions through environmental interaction.* (代理通过环境交互学习进行决策。)*Intelligent agents perceive states and take actions to maximize rewards.* (智能代理感知状态并采取行动以最大化奖励。)
▸ 搭配: intelligent agent / learning agent / autonomous agent
▸ 同义: learning system | 反义: —
▸ 相关术语: reinforcement learning, environment, policy

### 204. Bellman equation /ˈbɛlmən ɪˈkweɪʒən/
**n.** 贝尔曼方程 *The Bellman equation expresses value function recursively.* (贝尔曼方程以递归方式表达价值函数。)*Bellman backup updates values using immediate reward and future value.* (贝尔曼备份使用即时奖励和未来价值更新值。)
▸ 搭配: Bellman equation / Bellman backup / Bellman update
▸ 同义: dynamic programming equation | 反义: —
▸ 相关术语: value function, dynamic programming, Q-learning

### 205. collaborative filtering /ˌkoʊˈlæbərətɪv ˈfɪltərɪŋ/
**n.** 协同过滤 *Collaborative filtering recommends items based on user similarity.* (协同过滤基于用户相似性推荐项。)*Matrix factorization learns latent factors for recommendations.* (矩阵分解学习推荐的潜在因素。)
▸ 搭配: collaborative filtering / user-based filtering / item-based filtering
▸ 同义: similarity-based recommendation | 反义: content-based
▸ 相关术语: recommendation system, matrix factorization, similarity

### 206. content-based /ˈkɑːntɛnt ˈbeɪsd/
**adj.** 基于内容的 *Content-based filtering recommends items similar to those user likes.* (基于内容的过滤推荐用户喜欢的相似项。)*Content features determine recommendations without user similarity data.* (内容特征确定建议，无需用户相似性数据。)
▸ 搭配: content-based recommendation / content features / feature matching
▸ 同义: feature-based recommendation | 反义: collaborative filtering
▸ 相关术语: recommendation system, similarity, content features

### 207. curriculum learning /kərˈrɪkjələm ˈlɜːrnɪŋ/
**n.** 课程学习 *Curriculum learning starts with easy tasks and progresses to harder ones.* (课程学习从简单任务开始，逐步进行到更难的任务。)*Curriculum training improves agent performance and convergence.* (课程训练改进了代理性能和收敛。)
▸ 搭配: curriculum learning / curriculum strategy / task progression
▸ 同义: progressive training | 反义: random task order
▸ 相关术语: reinforcement learning, training strategy, task difficulty

### 208. decision making /dɪˈsɪʒən ˈmeɪkɪŋ/
**n.** 决策 *Decision making selects actions that achieve goals in environments.* (决策选择在环境中实现目标的行动。)*Autonomous decision making enables independent agent behavior.* (自主决策使独立的代理行为成为可能。)
▸ 搭配: decision making process / decision policy / optimal decision
▸ 同义: action selection | 反义: —
▸ 相关术语: policy, reinforcement learning, agent

### 209. discount factor /ˈdɪskaʊnt ˈfæktər/
**n.** 折扣因子 *Discount factor determines importance of future rewards versus immediate ones.* (折扣因子确定未来奖励相对于立即奖励的重要性。)*Lower discount factors emphasize immediate rewards.* (较低的折扣因子强调立即奖励。)
▸ 搭配: discount factor / discount rate / gamma parameter
▸ 同义: future value weight | 反义: —
▸ 相关术语: value function, reward, reinforcement learning

### 210. DQN /ˌdiː ˈkjuː ˈɛn/
**n.** 深度Q网络 *DQN combines Q-learning with neural networks for high-dimensional state spaces.* (DQN将Q学习与神经网络结合用于高维状态空间。)*Experience replay and target networks stabilize DQN training.* (经验回放和目标网络稳定了DQN训练。)
▸ 搭配: DQN network / deep Q-learning / DQN algorithm
▸ 同义: deep Q-learning | 反义: tabular Q-learning
▸ 相关术语: Q-learning, neural network, reinforcement learning

### 211. environment /ɪnˈvaɪrənmənt/
**n.** 环境 *Environments provide states and rewards for agent learning.* (环境为代理学习提供状态和奖励。)*Simulated environments enable safe training before deployment.* (模拟环境在部署前实现安全训练。)
▸ 搭配: learning environment / simulated environment / interactive environment
▸ 同义: task environment | 反义: —
▸ 相关术语: agent, state, reward, reinforcement learning

### 212. epsilon-greedy /ˈɛpsɪlɑːn ˈɡriːdi/
**n.** ε-贪心策略 *Epsilon-greedy balances exploitation of known rewards with exploration.* (ε-贪心平衡了已知奖励的利用与探索。)*Higher epsilon increases exploration probability.* (较高的epsilon增加了探索概率。)
▸ 搭配: epsilon-greedy strategy / exploration parameter / exploitation-exploration
▸ 同义: action selection strategy | 反义: pure exploitation
▸ 相关术语: exploration, exploitation, policy, Q-learning

### 213. event /ɪˈvɛnt/
**n.** 事件 *Events represent state transitions and rewards in reinforcement learning.* (事件表示强化学习中的状态转换和奖励。)*Event-driven updates process transitions as they occur.* (事件驱动的更新在转换发生时处理它们。)
▸ 搭配: state transition / reward event / experience tuple
▸ 同义: transition, interaction | 反义: —
▸ 相关术语: state, action, reward, reinforcement learning

### 214. experience replay /ɪkˈspɪriəns rɪˈpleɪ/
**n.** 经验回放 *Experience replay samples past transitions for training.* (经验回放为训练抽样过去的转换。)*Experience replay breaks correlation between consecutive samples.* (经验回放打破连续样本之间的相关性。)
▸ 搭配: experience replay buffer / replay memory / batch sampling
▸ 同义: memory buffer | 反义: online learning
▸ 相关术语: DQN, training stability, memory buffer

### 215. exploration /ˌɛkspləˈreɪʃən/
**n.** 探索 *Exploration discovers new states and potential rewards.* (探索发现新状态和潜在奖励。)*Balancing exploration and exploitation is central to reinforcement learning.* (平衡探索和利用是强化学习的核心。)
▸ 搭配: exploration strategy / exploration-exploitation / exploration rate
▸ 同义: discovery | 反义: exploitation
▸ 相关术语: exploitation, policy, epsilon-greedy

### 216. exploitation /ˌɛkˈsplɔɪˈteɪʃən/
**n.** 利用 *Exploitation uses known rewards to maximize immediate returns.* (利用使用已知奖励来最大化即时收益。)*Over-exploitation prevents agents from discovering better policies.* (过度利用防止代理发现更好的策略。)
▸ 搭配: exploitation strategy / exploration-exploitation tradeoff / greedy action
▸ 同义: reward maximization | 反义: exploration
▸ 相关术语: exploration, epsilon-greedy, policy

### 217. game theory /ɡeɪm ˈθɪəri/
**n.** 博弈论 *Game theory analyzes multi-agent interactions and strategic behavior.* (博弈论分析多代理交互和战略行为。)*Nash equilibrium represents stable multi-agent solutions.* (纳什均衡表示稳定的多代理解决方案。)
▸ 搭配: game theory / multi-agent game / strategic interaction
▸ 同义: strategic analysis | 反义: single-agent optimization
▸ 相关术语: multi-agent, cooperative game, competitive game

### 218. model-based /ˈmɑːdəl ˈbeɪsd/
**adj.** 基于模型的 *Model-based methods learn environment dynamics for planning.* (基于模型的方法学习用于规划的环境动力学。)*Model-based RL enables sample efficiency through planning.* (基于模型的RL通过规划实现样本效率。)
▸ 搭配: model-based reinforcement learning / learned model / planning
▸ 同义: planning-based | 反义: model-free
▸ 相关术语: model learning, planning, dynamics model

### 219. model-free /ˈmɑːdəl ˈfriː/
**adj.** 无模型的 *Model-free methods learn policies directly without learning environment dynamics.* (无模型的方法直接学习策略而无需学习环境动力学。)*Q-learning and policy gradients are model-free approaches.* (Q学习和策略梯度是无模型的方法。)
▸ 搭配: model-free reinforcement learning / direct learning / policy learning
▸ 同义: direct policy learning | 反义: model-based
▸ 相关术语: policy learning, Q-learning, policy gradient

### 220. Monte Carlo /ˌmɑːnti ˈkɑːrlo/
**n.** 蒙特卡洛方法 *Monte Carlo methods estimate returns from episode samples.* (蒙特卡洛方法从剧集样本估计收益。)*Monte Carlo requires complete episodes for updates.* (蒙特卡洛需要完整的剧集进行更新。)
▸ 搭配: Monte Carlo sampling / Monte Carlo estimation / episode return
▸ 同义: sampling-based method | 反义: temporal difference
▸ 相关术语: temporal difference, value function, episode

### 221. multi-agent /ˌmʌltɪ ˈeɪdʒənt/
**adj.** 多代理的 *Multi-agent systems involve multiple learning agents.* (多代理系统涉及多个学习代理。)*Cooperative multi-agent learning enables coordination.* (协作多代理学习使协调成为可能。)
▸ 搭配: multi-agent reinforcement learning / multi-agent system / agent interaction
▸ 同义: multi-player | 反义: single-agent
▸ 相关术语: agent, game theory, cooperation

### 222. Nash equilibrium /næʃ ɪˈkwɪlɪbriəm/
**n.** 纳什均衡 *Nash equilibrium is a state where no agent benefits from unilateral changes.* (纳什均衡是一种状态，其中任何代理都不能从单边改变中受益。)*Nash equilibrium represents stable multi-agent solutions.* (纳什均衡表示稳定的多代理解决方案。)
▸ 搭配: Nash equilibrium / equilibrium strategy / equilibrium point
▸ 同义: equilibrium solution | 反义: —
▸ 相关术语: game theory, multi-agent, strategic interaction

### 223. off-policy /ˌɔːf ˈpɑːləsi/
**adj.** 离策略的 *Off-policy learning uses data from different policies.* (离策略学习使用来自不同策略的数据。)*Q-learning is off-policy because it can learn optimal policy from exploratory data.* (Q学习是离策略的，因为它可以从探索数据中学习最优策略。)
▸ 搭配: off-policy learning / off-policy algorithm / importance weighting
▸ 同义: off-policy method | 反义: on-policy
▸ 相关术语: on-policy, importance sampling, Q-learning

### 224. on-policy /ˌɑːn ˈpɑːləsi/
**adj.** 在策略的 *On-policy learning only uses data from current policy.* (在策略的学习仅使用来自当前策略的数据。)*Policy gradient methods are on-policy.* (策略梯度方法是在策略的。)
▸ 搭配: on-policy learning / on-policy algorithm / current policy
▸ 同义: on-policy method | 反义: off-policy
▸ 相关术语: off-policy, policy gradient, learning algorithm

### 225. perception /pərˈsɛpʃən/
**n.** 感知 *Perception enables agents to understand environmental observations.* (感知使代理能够理解环境观察。)*Perceptual learning bridges raw sensory data to abstract representations.* (感知学习将原始感觉数据桥接到抽象表示。)
▸ 搭配: agent perception / sensory perception / perception system
▸ 同义: observation, sensing | 反义: action
▸ 相关术语: state, sensor, observation, reinforcement learning

### 226. planning /ˈplænɪŋ/
**n.** 规划 *Planning determines action sequences to achieve goals.* (规划确定实现目标的行动序列。)*Model-based planning uses learned dynamics models.* (基于模型的规划使用学习的动力学模型。)
▸ 搭配: planning algorithm / path planning / action planning
▸ 同义: decision planning | 反义: reactive control
▸ 相关术语: model-based learning, policy, decision making

### 227. policy /ˈpɑːləsi/
**n.** 策略 *Policy maps states to actions for decision making.* (策略将状态映射到行动以进行决策。)*Optimal policy maximizes expected cumulative reward.* (最优策略最大化了期望的累积奖励。)
▸ 搭配: learning policy / optimal policy / policy gradient
▸ 同义: decision rule | 反义: random action
▸ 相关术语: policy learning, reinforcement learning, value function

### 228. policy gradient /ˈpɑːləsi ˈɡreɪdiənt/
**n.** 策略梯度 *Policy gradient directly optimizes policy parameters.* (策略梯度直接优化策略参数。)*Policy gradient methods learn from episode returns.* (策略梯度方法从剧集收益中学习。)
▸ 搭配: policy gradient method / policy gradient algorithm / REINFORCE
▸ 同义: direct policy optimization | 反义: value-based method
▸ 相关术语: actor-critic, policy, gradient descent

### 229. PPO /ˌpiː ˈpiː oʊ/
**n.** 近端策略优化 *PPO uses clipped objectives to prevent large policy changes.* (PPO使用裁剪的目标来防止大的策略变化。)*PPO balances stability and sample efficiency.* (PPO平衡了稳定性和样本效率。)
▸ 搭配: PPO algorithm / proximal policy optimization / policy update
▸ 同义: policy gradient method | 反义: —
▸ 相关术语: policy gradient, trust region, TRPO

### 230. Q-learning /ˈkjuː ˈlɜːrnɪŋ/
**n.** Q学习 *Q-learning learns optimal action values without knowing transitions.* (Q学习学习最优行动值而无需了解转换。)*Q-learning converges to optimal policy under certain conditions.* (Q学习在特定条件下收敛到最优策略。)
▸ 搭配: Q-learning algorithm / Q-value / Q-function
▸ 同义: temporal difference learning | 反义: policy gradient
▸ 相关术语: value function, temporal difference, DQN

### 231. Q-value /ˈkjuː ˈvæljuː/
**n.** Q值 *Q-values estimate expected cumulative reward for state-action pairs.* (Q值估计状态-行动对的期望累积奖励。)*Q-learning updates Q-values toward bootstrapped targets.* (Q学习将Q值更新到自举目标。)
▸ 搭配: Q-value / action value / Q-function
▸ 同义: action value | 反义: state value
▸ 相关术语: value function, Q-learning, temporal difference

### 232. recommendation system /ˌrɛkəmɛnˈdeɪʃən ˈsɪstəm/
**n.** 推荐系统 *Recommendation systems suggest items users may prefer.* (推荐系统建议用户可能喜欢的项。)*Collaborative and content-based filtering improve recommendations.* (协同和基于内容的过滤改进了建议。)
▸ 搭配: recommendation system / recommender / collaborative filtering
▸ 同义: recommendation engine | 反义: —
▸ 相关术语: collaborative filtering, matrix factorization, rating prediction

### 233. reward /rɪˈwɔːrd/
**n.** 奖励 *Rewards signal agent performance in reinforcement learning.* (奖励在强化学习中发出代理性能的信号。)*Reward shaping influences agent behavior through carefully designed rewards.* (奖励塑造通过精心设计的奖励影响代理行为。)
▸ 搭配: reward signal / reward function / reward shaping
▸ 同义: reinforcement | 反义: penalty
▸ 相关术语: reinforcement learning, policy, value function

### 234. robot /ˈroʊbɑːt/
**n.** 机器人 *Robots use reinforcement learning for autonomous control.* (机器人使用强化学习进行自主控制。)*Robotic learning enables robots to perform complex manipulation tasks.* (机器人学习使机器人能够执行复杂的操纵任务。)
▸ 搭配: robot learning / autonomous robot / robot control
▸ 同义: autonomous machine | 反义: —
▸ 相关术语: reinforcement learning, control, autonomous system

### 235. robotics /roʊˈbɑːtɪks/
**n.** 机器人学 *Robotics combines hardware and learning algorithms for autonomous systems.* (机器人学结合了硬件和学习算法以实现自主系统。)*Robotic systems require planning, perception, and control.* (机器人系统需要规划、感知和控制。)
▸ 搭配: robotics system / robot manipulation / autonomous robotics
▸ 同义: robot engineering | 反义: —
▸ 相关术语: robot, control system, autonomous system

### 236. self-driving /ˌsɛlfˈdraɪvɪŋ/
**adj.** 自动驾驶的 *Self-driving cars use deep reinforcement learning for navigation.* (自动驾驶汽车使用深度强化学习进行导航。)*Self-driving requires perception, planning, and control integration.* (自动驾驶需要感知、规划和控制的整合。)
▸ 搭配: self-driving car / autonomous vehicle / self-driving capability
▸ 同义: autonomous driving | 反义: manual driving
▸ 相关术语: autonomous system, reinforcement learning, vehicle control

### 237. state /steɪt/
**n.** 状态 *States represent current environment information for agents.* (状态表示代理的当前环境信息。)*Markov states contain sufficient information for optimal decisions.* (马尔可夫状态包含最优决策的充分信息。)
▸ 搭配: state space / state transition / state representation
▸ 同义: observation | 反义: action
▸ 相关术语: action, environment, reinforcement learning

### 238. temporal difference /ˈtɛmpərəl ˈdɪfərəns/
**n.** 时间差分 *Temporal difference combines Monte Carlo and dynamic programming.* (时间差分结合了蒙特卡洛和动态规划。)*TD learning bootstraps value estimates from other values.* (TD学习从其他值自举价值估计。)
▸ 搭配: temporal difference learning / TD algorithm / TD error
▸ 同义: TD learning | 反义: Monte Carlo
▸ 相关术语: Q-learning, value function, bootstrapping

### 239. TRPO /ˌtiː ɑːr ˈpiː oʊ/
**n.** 信任区域策略优化 *TRPO constrains policy updates within trust regions.* (TRPO限制信任区域内的策略更新。)*Trust region constraints prevent destructive large policy changes.* (信任区域约束防止破坏性的大策略变化。)
▸ 搭配: TRPO algorithm / trust region / policy optimization
▸ 同义: trust region method | 反义: unconstrained optimization
▸ 相关术语: policy gradient, PPO, constraint optimization

### 240. value function /ˈvæljuː ˈfʌŋkʃən/
**n.** 价值函数 *Value functions estimate expected cumulative rewards.* (价值函数估计期望的累积奖励。)*State value and action value are two types of value functions.* (状态值和行动值是价值函数的两种类型。)
▸ 搭配: value function approximation / state value / action value
▸ 同义: reward prediction | 反义: policy
▸ 相关术语: Q-learning, reward, reinforcement learning

## AI应用与伦理 (241-300)

### 241. ablation study /ˌæbˈleɪʃən ˈstʌdi/
**n.** 消融研究 *Ablation studies remove components to analyze their contribution.* (消融研究移除组件以分析其贡献。)*Systematic ablation identifies which model components are essential.* (系统消融识别哪些模型组件是必不可少的。)
▸ 搭配: ablation study / component analysis / contribution analysis
▸ 同义: component analysis | 反义: —
▸ 相关术语: model analysis, empirical evaluation, feature importance

### 242. accountability /əˌkaʊntəˈbɪlɪti/
**n.** 问责 *Accountability ensures AI systems can be held responsible.* (问责确保AI系统可以被追究责任。)*Accountability mechanisms are essential for trustworthy AI deployment.* (问责机制对于可信的AI部署至关重要。)
▸ 搭配: accountability mechanism / responsibility / AI accountability
▸ 同义: responsibility | 反义: unaccountability
▸ 相关术语: transparency, fairness, trustworthy AI

### 243. adversarial attack /ˌædˈvɜːrseɪriəl əˈtæk/
**n.** 对抗攻击 *Adversarial attacks manipulate inputs to fool models.* (对抗攻击操纵输入以欺骗模型。)*Adversarial robustness measures resistance to malicious perturbations.* (对抗鲁棒性测量对恶意扰动的抵抗力。)
▸ 搭配: adversarial attack / adversarial example / perturbation
▸ 同义: evasion attack | 反义: robust model
▸ 相关术语: robustness, safety, adversarial training

### 244. AGI /ˌeɪ dʒiː ˈaɪ/
**n.** 通用人工智能 *AGI refers to AI systems with human-level general intelligence.* (AGI指具有人类水平通用智能的AI系统。)*AGI remains a long-term research goal.* (AGI仍然是一个长期研究目标。)
▸ 搭配: artificial general intelligence / AGI capability / general intelligence
▸ 同义: general intelligence | 反义: narrow AI
▸ 相关术语: artificial intelligence, narrow AI, superintelligence

### 245. algorithm bias /ˈælɡərɪðəm ˈbaɪəs/
**n.** 算法偏差 *Algorithm bias causes unfair outcomes for certain groups.* (算法偏差对某些群体造成不公平的结果。)*Bias detection and mitigation improve algorithmic fairness.* (偏差检测和缓解改进了算法公平性。)
▸ 搭配: algorithmic bias / bias detection / bias mitigation
▸ 同义: fairness violation | 反义: fairness
▸ 相关术语: fairness, bias, discrimination

### 246. alignment /əˈlaɪnmənt/
**n.** 对齐 *Alignment ensures AI behavior matches intended values and goals.* (对齐确保AI行为与预期的价值和目标相匹配。)*AI alignment is crucial for safe advanced systems.* (AI对齐对于安全的先进系统至关重要。)
▸ 搭配: AI alignment / value alignment / goal alignment
▸ 同义: value alignment | 反义: misalignment
▸ 相关术语: AI safety, values, superintelligence

### 247. artificial intelligence /ˌɑːrtɪˈfɪʃəl ɪnˈtɛlɪdʒəns/
**n.** 人工智能 *Artificial intelligence encompasses machines that exhibit intelligent behavior.* (人工智能包括表现出智能行为的机器。)*AI applications span healthcare, finance, and education.* (AI应用涵盖医疗、金融和教育。)
▸ 搭配: artificial intelligence system / AI application / AI development
▸ 同义: AI, machine intelligence | 反义: human intelligence
▸ 相关术语: machine learning, deep learning, neural network

### 248. autonomous /ɔːˈtɑːnəməs/
**adj.** 自主的 *Autonomous systems make decisions without human intervention.* (自主系统在没有人类干预的情况下进行决策。)*Autonomous vehicles navigate roads independently.* (自动驾驶车辆独立导航道路。)
▸ 搭配: autonomous system / autonomous vehicle / autonomous agent
▸ 同义: self-directed, independent | 反义: controlled, supervised
▸ 相关术语: robot, decision making, control system

### 249. benchmark /ˈbɛntʃmɑːrk/
**n.** 基准 *Benchmarks provide standardized tasks for model evaluation.* (基准为模型评估提供标准化的任务。)*Leaderboards track state-of-the-art performance on benchmarks.* (排行榜跟踪基准上的最先进性能。)
▸ 搭配: benchmark dataset / performance benchmark / evaluation benchmark
▸ 同义: evaluation standard | 反义: —
▸ 相关术语: evaluation metric, leaderboard, SOTA

### 250. bias /ˈbaɪəs/
**n.** 偏见 *Bias in training data causes AI systems to make unfair predictions.* (训练数据中的偏见导致AI系统进行不公平的预测。)*Reducing bias improves model fairness across demographics.* (减少偏见改进了各种人口统计的模型公平性。)
▸ 搭配: training bias / demographic bias / algorithmic bias
▸ 同义: unfairness, discrimination | 反义: fairness
▸ 相关术语: fairness, discrimination, representation bias


### 251. calibration /ˌkælɪˈbreɪʃən/
**n.** 校准 *Calibration adjusts model predictions to match true confidence levels.* (校准调整模型预测以匹配真实的置信度。)*Well-calibrated models provide reliable uncertainty estimates.* (精确校准的模型提供可靠的不确定性估计。)
▸ 搭配: prediction calibration / confidence calibration / temperature scaling
▸ 同义: confidence adjustment | 反义: miscalibration
▸ 相关术语: confidence score, uncertainty, probability

### 252. chatbot /ˈtʃætbɑːt/
**n.** 聊天机器人 *Chatbots engage in natural conversations with users.* (聊天机器人与用户进行自然对话。)*Modern chatbots use transformer models for coherent responses.* (现代聊天机器人使用transformer模型进行连贯的响应。)
▸ 搭配: conversational chatbot / dialogue chatbot / chatbot response
▸ 同义: conversational agent | 反义: task-specific bot
▸ 相关术语: dialogue system, NLP, conversation

### 253. commodity /kəˈmɑːdɪti/
**n.** 商品 *AI models are increasingly treated as commodities.* (AI模型越来越多地被视为商品。)*Commoditization reduces AI development and deployment costs.* (商品化降低了AI开发和部署成本。)
▸ 搭配: AI commodity / model commodity / commodity service
▸ 同义: standardized product | 反义: specialized solution
▸ 相关术语: AI service, deployment, commercialization

### 254. competitive /kəmˈpɛtɪtɪv/
**adj.** 竞争性的 *Competitive game-playing requires multi-agent reinforcement learning.* (竞争性游戏需要多代理强化学习。)*Competitive markets drive AI innovation.* (竞争市场推动AI创新。)
▸ 搭配: competitive game / competitive behavior / competitive advantage
▸ 同义: adversarial, antagonistic | 反义: cooperative
▸ 相关术语: multi-agent, game theory, competition

### 255. compliance /kəmˈplaɪəns/
**n.** 合规 *AI compliance ensures systems meet regulatory requirements.* (AI合规确保系统满足监管要求。)*GDPR compliance requires careful data handling in AI systems.* (GDPR合规需要在AI系统中谨慎处理数据。)
▸ 搭配: regulatory compliance / AI compliance / data compliance
▸ 同义: adherence, conformity | 反义: violation
▸ 相关术语: regulation, ethics, transparency

### 256. contrastive learning /ˈkɑːntræstɪv ˈlɜːrnɪŋ/
**n.** 对比学习 *Contrastive learning trains models using similarity and dissimilarity.* (对比学习使用相似性和差异性训练模型。)*SimCLR and BYOL are popular contrastive learning methods.* (SimCLR和BYOL是流行的对比学习方法。)
▸ 搭配: contrastive loss / contrastive framework / similarity metric
▸ 同义: similarity learning | 反义: classification learning
▸ 相关术语: self-supervised learning, representation learning

### 257. cooperative /koʊˈɑːpərətɪv/
**adj.** 合作的 *Cooperative multi-agent systems coordinate to achieve shared goals.* (合作多代理系统协调以实现共享目标。)*Cooperative behavior improves collective performance.* (合作行为改进了集体性能。)
▸ 搭配: cooperative learning / cooperative game / cooperative behavior
▸ 同义: collaborative | 反义: competitive
▸ 相关术语: multi-agent, game theory, collaboration

### 258. cybersecurity /ˌsaɪbərˈsɪkjərɪti/
**n.** 网络安全 *AI enhances cybersecurity through anomaly detection.* (AI通过异常检测增强了网络安全。)*Adversarial attacks threaten AI-based security systems.* (对抗攻击威胁基于AI的安全系统。)
▸ 搭配: AI cybersecurity / security threat / anomaly detection
▸ 同义: security protection | 反义: vulnerability
▸ 相关术语: security, adversarial attack, robustness

### 259. deepfake /ˈdiːpˌfeɪk/
**n.** 深度伪造 *Deepfakes raise concerns about authentic content verification.* (深度伪造引起了对真实内容验证的担忧。)*Detection systems combat deepfake misinformation.* (检测系统对抗深度伪造错误信息。)
▸ 搭配: deepfake detection / deepfake video / synthetic media
▸ 同义: synthetic face | 反义: authentic
▸ 相关术语: image synthesis, GAN, media manipulation

### 260. differential privacy /ˌdɪfəˈrenʃəl ˈpraɪvəsi/
**n.** 差分隐私 *Differential privacy protects individual data in training.* (差分隐私保护训练中的个人数据。)*Differential privacy adds noise to prevent re-identification.* (差分隐私添加噪声以防止重新识别。)
▸ 搭配: differential privacy / privacy protection / privacy guarantee
▸ 同义: data privacy | 反义: data exposure
▸ 相关术语: privacy, federated learning, data protection

### 261. discriminator /dɪˈskrɪmɪˌneɪtər/
**n.** 判别器 *Discriminators in GANs learn to distinguish real from fake data.* (GAN中的判别器学习区分真实和虚假数据。)*Adversarial training between generator and discriminator produces quality samples.* (生成器和判别器之间的对抗性训练产生高质量的样本。)
▸ 搭配: discriminator network / adversarial training / GAN discriminator
▸ 同义: adversarial network | 反义: generator
▸ 相关术语: GAN, generator, adversarial training

### 262. distribution shift /ˌdɪstrɪˈbjuːʃən ʃɪft/
**n.** 分布偏移 *Distribution shift occurs when test data differs from training data.* (当测试数据与训练数据不同时发生分布偏移。)*Models degrade under distribution shift due to domain mismatch.* (由于域不匹配，模型在分布偏移下会降低。)
▸ 搭配: data distribution shift / domain shift / dataset bias
▸ 同义: domain shift, covariate shift | 反义: distribution consistency
▸ 相关术语: domain adaptation, generalization, transfer learning

### 263. edge computing /ɛdʒ kəmˈpjuːtɪŋ/
**n.** 边缘计算 *Edge computing runs inference on devices rather than cloud servers.* (边缘计算在设备上运行推理而不是云服务器。)*Edge deployment reduces latency for real-time AI applications.* (边缘部署为实时AI应用减少了延迟。)
▸ 搭配: edge deployment / on-device inference / mobile inference
▸ 同义: on-device computing | 反义: cloud computing
▸ 相关术语: inference optimization, latency, deployment

### 264. evaluation /ɪˌvæljuˈeɪʃən/
**n.** 评估 *Rigorous evaluation on held-out test sets assesses true performance.* (在保留的测试集上进行严格评估以评估真实性能。)*Benchmark evaluation enables fair model comparison.* (基准评估实现公平的模型比较。)
▸ 搭配: model evaluation / performance evaluation / benchmark evaluation
▸ 同义: assessment, testing | 反义: training
▸ 相关术语: metric, benchmark, generalization

### 265. explainability /ɪkˌspleɪnəˈbɪlɪti/
**n.** 可解释性 *Explainability makes AI decisions understandable to humans.* (可解释性使AI决策对人类可以理解。)*Attention visualizations provide explainability in neural networks.* (注意力可视化在神经网络中提供可解释性。)
▸ 搭配: model explainability / explanation method / interpretability
▸ 同义: interpretability | 反义: black box
▸ 相关术语: interpretability, transparency, XAI

### 266. fairness /ˈfɛrnəs/
**n.** 公平性 *Fairness ensures AI decisions treat groups equitably.* (公平性确保AI决策公平对待各个群体。)*Fairness metrics measure and mitigate algorithmic discrimination.* (公平性指标测量和缓解算法歧视。)
▸ 搭配: algorithmic fairness / fairness metric / bias mitigation
▸ 同义: equity, impartiality | 反义: discrimination
▸ 相关术语: bias, discrimination, accountability

### 267. federated learning /ˈfɛdərətɪd ˈlɜːrnɪŋ/
**n.** 联邦学习 *Federated learning trains models across decentralized devices.* (联邦学习在分散设备上训练模型。)*Federated learning protects privacy by avoiding data centralization.* (联邦学习通过避免数据集中化来保护隐私。)
▸ 搭配: federated learning / distributed training / privacy-preserving learning
▸ 同义: distributed learning | 反义: centralized learning
▸ 相关术语: privacy, distributed training, decentralized

### 268. fine-grained /ˌfaɪn ˈɡreɪnd/
**adj.** 细粒度的 *Fine-grained recognition distinguishes subtle differences between categories.* (细粒度识别区分类别之间的微妙差异。)*Fine-grained analysis provides detailed insights.* (细粒度分析提供了详细的见解。)
▸ 搭配: fine-grained classification / fine-grained recognition / fine-grained detail
▸ 同义: detailed, granular | 反义: coarse-grained
▸ 相关术语: classification, object recognition, detail

### 269. GAN /ɡæn/
**n.** 生成对抗网络 *GANs pit generator against discriminator for data synthesis.* (GAN让生成器与判别器相对立以进行数据合成。)*StyleGAN produces high-quality synthetic images.* (StyleGAN生成高质量的合成图像。)
▸ 搭配: GAN architecture / generative adversarial network / adversarial training
▸ 同义: generative model | 反义: discriminative model
▸ 相关术语: generator, discriminator, image generation

### 270. generalization /ˌdʒɛnərəlaɪˈzeɪʃən/
**n.** 泛化 *Generalization measures how well models perform on unseen data.* (泛化测量模型在未见数据上的性能。)*Better generalization reduces the need for labeled data.* (更好的泛化减少了对标记数据的需求。)
▸ 搭配: generalization error / generalization ability / generalization gap
▸ 同义: transfer ability | 反义: overfitting
▸ 相关术语: overfitting, underfitting, validation

### 271. generator /ˈdʒɛnərətər/
**n.** 生成器 *Generators in GANs create realistic synthetic data.* (GAN中的生成器创建逼真的合成数据。)*Generator networks learn to produce samples from noise.* (生成器网络学习从噪声中生成样本。)
▸ 搭配: generator network / data generation / generative model
▸ 同义: synthetic model | 反义: discriminator
▸ 相关术语: GAN, discriminator, image generation

### 272. graph /ɡræf/
**n.** 图 *Graph neural networks process structured relational data.* (图神经网络处理结构化关系数据。)*Knowledge graphs represent semantic relationships as graphs.* (知识图表示语义关系作为图。)
▸ 搭配: graph neural network / knowledge graph / graph structure
▸ 同义: network, structure | 反义: —
▸ 相关术语: graph neural network, knowledge graph, relational data

### 273. hallucination /ˌhæluːsɪˈneɪʃən/
**n.** 幻觉 *Hallucinations occur when models generate false information.* (当模型生成虚假信息时发生幻觉。)*Reducing hallucinations is critical for trustworthy AI.* (减少幻觉对于可信AI至关重要。)
▸ 搭配: model hallucination / hallucination problem / reduce hallucination
▸ 同义: confabulation | 反义: factual accuracy
▸ 相关术语: factuality, truth, language model

### 274. healthcare /ˈhɛlθkɛr/
**n.** 医疗保健 *AI improves healthcare through disease diagnosis and drug discovery.* (AI通过疾病诊断和药物发现改进医疗保健。)*AI medical systems must be validated for safety and effectiveness.* (AI医疗系统必须验证其安全性和有效性。)
▸ 搭配: healthcare AI / medical AI / diagnosis system
▸ 同义: medical application | 反义: —
▸ 相关术语: medical AI, diagnosis, health monitoring

### 275. interpretability /ɪnˌtɜːrprətəˈbɪlɪti/
**n.** 可理解性 *Interpretability allows understanding of model decision processes.* (可理解性允许理解模型决策过程。)*Linear models have better interpretability than deep networks.* (线性模型的可理解性优于深度网络。)
▸ 搭配: model interpretability / interpretable model / interpretation method
▸ 同义: explainability | 反义: black box
▸ 相关术语: explainability, transparency, feature importance

### 276. latency /ˈleɪtənsi/
**n.** 延迟 *Inference latency must be minimized for real-time applications.* (推理延迟必须最小化以应用于实时应用。)*Model quantization reduces latency and computational cost.* (模型量化减少了延迟和计算成本。)
▸ 搭配: inference latency / response latency / latency reduction
▸ 同义: delay, response time | 反义: low latency
▸ 相关术语: inference time, performance, real-time

### 277. leaderboard /ˈlɛdərˌbɔːrd/
**n.** 排行榜 *Leaderboards track state-of-the-art performance on benchmarks.* (排行榜跟踪基准上的最先进性能。)*Competitive leaderboards drive research progress.* (竞争排行榜推动研究进展。)
▸ 搭配: benchmark leaderboard / performance ranking / competition leaderboard
▸ 同义: ranking, scoreboard | 反义: —
▸ 相关术语: benchmark, SOTA, evaluation

### 278. machine translation /məˈʃiːn trænsˈleɪʃən/
**n.** 机器翻译 *Neural machine translation using transformers achieves high-quality translation.* (使用transformer的神经机器翻译实现高质量翻译。)*Machine translation enables cross-lingual communication.* (机器翻译使跨语言通信成为可能。)
▸ 搭配: neural machine translation / translation quality / multilingual translation
▸ 同义: automated translation | 反义: human translation
▸ 相关术语: NLP, sequence-to-sequence, transformer

### 279. meta-learning /ˌmɛtə ˈlɜːrnɪŋ/
**n.** 元学习 *Meta-learning enables models to learn how to learn from few examples.* (元学习使模型能够学习如何从少数示例中学习。)*Few-shot learning benefits from meta-learning.* (少样本学习受益于元学习。)
▸ 搭配: meta-learning algorithm / learning to learn / model-agnostic meta-learning
▸ 同义: learning to learn | 反义: conventional learning
▸ 相关术语: few-shot learning, transfer learning, adaptation

### 280. misinformation /ˌmɪsɪnfərˈmeɪʃən/
**n.** 错误信息 *AI helps detect and combat misinformation spread.* (AI帮助检测和对抗错误信息的传播。)*Deepfakes generate misinformation at scale.* (深度伪造大规模生成错误信息。)
▸ 搭配: misinformation detection / fake news / disinformation
▸ 同义: false information | 反义: factual information
▸ 相关术语: fact-checking, deepfake, credibility

### 281. misogyny /mɪˈsɑːdʒəni/
**n.** 厌女 *AI systems can perpetuate misogyny through biased training data.* (AI系统可以通过偏见的训练数据延续厌女。)*Bias mitigation reduces harmful stereotypes in AI.* (偏差缓解减少了AI中的有害刻板印象。)
▸ 搭配: gender bias / sexism / stereotyping
▸ 同义: gender bias, discrimination | 反义: gender equality
▸ 相关术语: bias, fairness, discrimination

### 282. mitigate /ˈmɪtɪˌɡeɪt/
**v.** 缓解 *Data augmentation mitigates overfitting in small datasets.* (数据增强缓解了小数据集中的过拟合。)*Regularization mitigates high variance models.* (正则化缓解了高方差模型。)
▸ 搭配: mitigate risk / mitigate bias / risk mitigation
▸ 同义: alleviate, reduce | 反义: exacerbate
▸ 相关术语: regularization, prevention, mitigation

### 283. model-agnostic /ˌmɑːdəl ˈæɡnɑːstɪk/
**adj.** 与模型无关的 *Model-agnostic meta-learning works with any model type.* (与模型无关的元学习适用于任何模型类型。)*Model-agnostic approaches provide broad applicability.* (与模型无关的方法提供广泛的适用性。)
▸ 搭配: model-agnostic approach / model-independent method / architecture-agnostic
▸ 同义: architecture-independent | 反义: model-specific
▸ 相关术语: meta-learning, generalization, flexibility

### 284. monitoring /ˈmɑːnɪtərɪŋ/
**n.** 监测 *Model monitoring tracks performance drift in production.* (模型监测跟踪生产中的性能漂移。)*Continuous monitoring ensures reliability of AI systems.* (连续监测确保AI系统的可靠性。)
▸ 搭配: performance monitoring / model drift / monitoring system
▸ 同义: tracking, observation | 反义: —
▸ 相关术语: production system, performance, deployment

### 285. multimodal /ˌmʌltiˈmoʊdəl/
**adj.** 多模态的 *Multimodal AI combines vision and language understanding.* (多模态AI结合了视觉和语言理解。)*Vision-language models handle images and text jointly.* (视觉-语言模型联合处理图像和文本。)
▸ 搭配: multimodal learning / multimodal model / vision-language
▸ 同义: cross-modal | 反义: unimodal
▸ 相关术语: vision-language, image-text, fusion

### 286. narrowing /ˈnæroʊɪŋ/
**n.** 缩小 *Narrowing performance gaps requires addressing systematic biases.* (缩小性能差距需要解决系统偏差。)*Targeted interventions can narrow achievement gaps.* (有针对性的干预可以缩小成就差距。)
▸ 搭配: performance gap / gap narrowing / disparity reduction
▸ 同义: closing, reducing | 反义: widening
▸ 相关术语: fairness, equity, performance

### 287. ontology /ɑːnˈtɑːlədʒi/
**n.** 本体 *Ontologies formally represent domain knowledge structures.* (本体正式表示域知识结构。)*Semantic web ontologies enable machine-readable knowledge.* (语义网本体使机器可读的知识成为可能。)
▸ 搭配: domain ontology / semantic ontology / knowledge representation
▸ 同义: knowledge structure | 反义: —
▸ 相关术语: knowledge graph, semantic web, knowledge representation

### 288. optimization /ˌɑːptɪməˈzeɪʃən/
**n.** 优化 *Model optimization compresses models for deployment.* (模型优化压缩模型以进行部署。)*Optimization-inference tradeoffs balance accuracy and efficiency.* (优化-推理权衡平衡准确性和效率。)
▸ 搭配: model optimization / inference optimization / quantization
▸ 同义: tuning, improvement | 反义: degradation
▸ 相关术语: pruning, quantization, deployment

### 289. out-of-distribution /ˌaʊt əv ˌdɪstrɪˈbjuːʃən/
**adj.** 分布外的 *Out-of-distribution detection identifies unusual inputs.* (分布外检测识别不寻常的输入。)*Models fail catastrophically on out-of-distribution data.* (模型在分布外的数据上灾难性地失败。)
▸ 搭配: out-of-distribution detection / OOD / anomaly detection
▸ 同义: anomalous, unusual | 反义: in-distribution
▸ 相关术语: anomaly detection, robustness, generalization

### 290. proprietary /prəˈpraɪətɛri/
**adj.** 专有的 *Proprietary AI models are closed-source and trade-secret protected.* (专有AI模型是闭源且受商业秘密保护的。)*Open-source alternatives to proprietary models are emerging.* (专有模型的开源替代方案正在出现。)
▸ 搭配: proprietary model / proprietary system / closed-source
▸ 同义: closed-source, trade-secret | 反义: open-source
▸ 相关术语: open-source, licensing, commercialization

### 291. pruning /ˈpruːnɪŋ/
**n.** 剪枝 *Pruning removes unimportant parameters to reduce model size.* (剪枝删除不重要的参数以减少模型大小。)*Weight pruning maintains accuracy while reducing computation.* (权重剪枝在减少计算的同时保持准确性。)
▸ 搭配: model pruning / weight pruning / structured pruning
▸ 同义: compression | 反义: expansion
▸ 相关术语: model optimization, quantization, compression

### 292. quantization /ˌkwɑːntɪˈzeɪʃən/
**n.** 量化 *Quantization reduces precision of model weights for efficiency.* (量化降低了模型权重的精度以提高效率。)*Post-training quantization enables fast inference.* (训练后量化使快速推理成为可能。)
▸ 搭配: model quantization / weight quantization / integer quantization
▸ 同义: compression, precision reduction | 反义: —
▸ 相关术语: model optimization, pruning, compression

### 293. racism /ˈreɪsɪzəm/
**n.** 种族主义 *AI systems can perpetuate racism through biased data.* (AI系统可以通过偏见的数据延续种族主义。)*Inclusive data and bias mitigation reduce racist outcomes.* (包容性数据和偏差缓解减少了种族主义结果。)
▸ 搭配: racial bias / discrimination / stereotyping
▸ 同义: discrimination, prejudice | 反义: equality
▸ 相关术语: bias, fairness, discrimination

### 294. recommendation /ˌrɛkəmɛnˈdeɪʃən/
**n.** 推荐 *Recommendation systems suggest relevant content to users.* (推荐系统向用户建议相关内容。)*Personalized recommendations improve user engagement.* (个性化推荐改进了用户参与度。)
▸ 搭配: recommendation system / personalized recommendation / recommendation engine
▸ 同义: suggestion | 反义: —
▸ 相关术语: recommendation system, collaborative filtering, personalization

### 295. reproducibility /ˌrɛprəˌdjuːsəˈbɪlɪti/
**n.** 可复现性 *Reproducibility requires sharing code and hyperparameters.* (可复现性需要共享代码和超参数。)*Reproducible research enables verification and improvement.* (可复现的研究使验证和改进成为可能。)
▸ 搭配: reproducibility crisis / reproducible experiment / reproducible results
▸ 同义: replicability | 反义: irreproducible
▸ 相关术语: research rigor, scientific method, transparency

### 296. robustness /roʊˈbʌstnəs/
**n.** 鲁棒性 *Robustness measures resistance to adversarial perturbations.* (鲁棒性测量对对抗扰动的抵抗力。)*Robust models maintain performance under distribution shift.* (鲁棒模型在分布偏移下保持性能。)
▸ 搭配: model robustness / adversarial robustness / robustness testing
▸ 同义: resilience, stability | 反义: fragility
▸ 相关术语: adversarial attack, reliability, safety

### 297. safety /ˈseɪfti/
**n.** 安全性 *AI safety research prevents harmful deployment of AI systems.* (AI安全研究防止AI系统的有害部署。)*Safety constraints guide beneficial AI development.* (安全约束指导有益的AI开发。)
▸ 搭配: AI safety / safety measure / safety constraint
▸ 同义: security, protection | 反义: risk, danger
▸ 相关术语: alignment, ethics, trustworthy AI

### 298. self-supervised /ˌsɛlfˈsuːpərvaɪzd/
**adj.** 自监督的 *Self-supervised learning uses unlabeled data effectively.* (自监督学习有效地使用未标记的数据。)*Masked language modeling is a self-supervised pre-training approach.* (掩码语言建模是自监督的预训练方法。)
▸ 搭配: self-supervised learning / self-supervised pre-training / contrastive learning
▸ 同义: unsupervised pre-training | 反义: supervised learning
▸ 相关术语: unsupervised learning, pre-training, unlabeled data

### 299. singularity /sɪŋˈɡjʊlærɪti/
**n.** 奇点 *AI singularity describes a hypothetical point where AI surpasses human intelligence.* (AI奇点描述了AI超越人类智能的假设点。)*Singularity remains speculative and debated.* (奇点仍然是推测性和有争议的。)
▸ 搭配: technological singularity / AI singularity / singularity point
▸ 同义: inflection point | 反义: —
▸ 相关术语: AGI, superintelligence, future of AI

### 300. SOTA /ˌɛs oʊ ˈtiː ˈeɪ/
**n.** 最先进的 *SOTA models establish performance benchmarks.* (SOTA模型建立了性能基准。)*Achieving SOTA results drives AI research forward.* (实现SOTA结果推动了AI研究向前发展。)
▸ 搭配: state-of-the-art / SOTA result / SOTA performance
▸ 同义: best performance | 反义: baseline
▸ 相关术语: benchmark, leaderboard, performance metric

## 数学与优化 (301-400)

### 301. absolute error /ˈæbsəluːt ˈɛrər/
**n.** 绝对误差 *Mean absolute error measures average prediction deviation.* (平均绝对误差测量平均预测偏差。)*Absolute error is less sensitive to outliers than squared error.* (绝对误差对离群值的敏感性低于平方误差。)
▸ 搭配: mean absolute error (MAE) / absolute deviation / error metric
▸ 同义: absolute deviation | 反义: —
▸ 相关术语: MAE, MSE, loss function, evaluation metric

### 302. activation function /ˌæktɪˈveɪʃən ˈfʌŋkʃən/
**n.** 激活函数 *Activation functions introduce non-linearity enabling complex function learning.* (激活函数引入非线性使复杂函数学习成为可能。)*ReLU activation is widely used due to computational efficiency.* (ReLU激活由于计算效率而被广泛使用。)
▸ 搭配: activation function / non-linear activation / ReLU
▸ 同义: non-linear function | 反义: linear function
▸ 相关术语: ReLU, sigmoid, tanh, softmax

### 303. adaptive /əˈdæptɪv/
**adj.** 自适应的 *Adaptive learning rates adjust per-parameter step sizes.* (自适应学习率调整每参数步长。)*Adaptive methods converge faster than fixed learning rates.* (自适应方法比固定学习率收敛更快。)
▸ 搭配: adaptive learning rate / adaptive method / parameter-specific
▸ 同义: adjustable, dynamic | 反义: fixed
▸ 相关术语: learning rate, Adam, RMSprop

### 304. affine /əˈfaɪn/
**adj.** 仿射的 *Affine transformations preserve parallel lines.* (仿射变换保留了平行线。)*Affine layers perform linear transformation with bias.* (仿射层执行带偏置的线性变换。)
▸ 搭配: affine transformation / affine layer / linear combination
▸ 同义: linear transformation | 反义: non-linear
▸ 相关术语: linear transformation, matrix multiplication

### 305. algorithm /ˈælɡərɪðəm/
**n.** 算法 *Optimization algorithms minimize loss functions iteratively.* (优化算法迭代地最小化损失函数。)*Different algorithms suit different problem structures.* (不同的算法适合不同的问题结构。)
▸ 搭配: optimization algorithm / gradient descent / convergence algorithm
▸ 同义: procedure, method | 反义: —
▸ 相关术语: gradient descent, optimization, convergence

### 306. annealing /əˈniːlɪŋ/
**n.** 退火 *Simulated annealing escapes local minima through probabilistic jumps.* (模拟退火通过概率跳跃逃离局部最小值。)*Temperature annealing gradually reduces exploration.* (温度退火逐渐减少探索。)
▸ 搭配: simulated annealing / temperature annealing / cooling schedule
▸ 同义: cooling, temperature reduction | 反义: —
▸ 相关术语: optimization, local minimum, metaheuristic

### 307. approximation /ˌæprɑːksɪˈmeɪʃən/
**n.** 近似 *Function approximation learns representations with limited expressiveness.* (函数近似学习具有有限表达能力的表示。)*Universal approximation theorem guarantees adequate network capacity.* (通用近似定理保证了足够的网络容量。)
▸ 搭配: function approximation / value approximation / neural approximation
▸ 同义: estimation, approximating | 反义: exact computation
▸ 相关术语: neural network, universal approximation, expressiveness

### 308. Bayesian /beɪˈziːən/
**adj.** 贝叶斯的 *Bayesian methods incorporate prior beliefs into inference.* (贝叶斯方法将先验信念纳入推断。)*Bayesian optimization efficiently searches hyperparameter spaces.* (贝叶斯优化有效地搜索超参数空间。)
▸ 搭配: Bayesian inference / Bayesian optimization / Bayesian network
▸ 同义: probabilistic | 反义: frequentist
▸ 相关术语: prior, posterior, inference, probability

### 309. Bellman /ˈbɛlmən/
**n.** 贝尔曼 *Bellman backup updates values recursively from transitions.* (贝尔曼备份从转换递归地更新值。)*Bellman equations enable efficient dynamic programming solutions.* (贝尔曼方程使高效的动态规划解决方案成为可能。)
▸ 搭配: Bellman equation / Bellman operator / Bellman backup
▸ 同义: recursive value update | 反义: —
▸ 相关术语: dynamic programming, value function, Q-learning

### 310. bias-variance /ˈbaɪəs ˈvɛriəns/
**n.** 偏差-方差 *Bias-variance tradeoff balances model simplicity and flexibility.* (偏差-方差权衡平衡了模型简单性和灵活性。)*High bias models are underfit; high variance models are overfit.* (高偏差模型欠拟合；高方差模型过度拟合。)
▸ 搭配: bias-variance tradeoff / decomposition / analysis
▸ 同义: fundamental tradeoff | 反义: —
▸ 相关术语: overfitting, underfitting, generalization

### 311. Boltzmann /ˈboʊltzmɑːn/
**n.** 玻尔兹曼 *Boltzmann machines are stochastic graphical models.* (玻尔兹曼机是随机图形模型。)*Restricted Boltzmann machines enable efficient learning.* (受限玻尔兹曼机使高效学习成为可能。)
▸ 搭配: Boltzmann machine / restricted Boltzmann machine (RBM) / energy model
▸ 同义: graphical model | 反义: deterministic model
▸ 相关术语: graphical model, energy model, deep belief network

### 312. bootstrap /ˈbuːtˌstræp/
**n.** 自举 *Bootstrapping estimates uncertainty by resampling data.* (自举通过重新采样数据来估计不确定性。)*Temporal difference methods bootstrap value estimates.* (时间差分方法自举价值估计。)
▸ 搭配: bootstrap sampling / confidence interval / TD bootstrapping
▸ 同义: resampling, iterative refinement | 反义: exact computation
▸ 相关术语: uncertainty, resampling, temporal difference

### 313. calculus /ˈkælkjələs/
**n.** 微积分 *Calculus of variations optimizes functional spaces.* (变分法优化函数空间。)*Calculus concepts underpin gradient descent and backpropagation.* (微积分概念支撑了梯度下降和反向传播。)
▸ 搭配: differential calculus / integral calculus / calculus of variations
▸ 同义: mathematical analysis | 反义: discrete mathematics
▸ 相关术语: derivative, integral, gradient

### 314. centroid /ˈsɛntrɔɪd/
**n.** 质心 *Centroids represent cluster centers in k-means clustering.* (质心代表k均值聚类中的簇中心。)*Centroid updates minimize within-cluster variance.* (质心更新最小化了簇内方差。)
▸ 搭配: cluster centroid / centroid position / centroid update
▸ 同义: cluster center | 反义: —
▸ 相关术语: clustering, k-means, cluster

### 315. conjugate /ˈkɑːndʒəɡət/
**adj.** 共轭的 *Conjugate gradient methods leverage problem structure for efficiency.* (共轭梯度方法利用问题结构以提高效率。)*Conjugate directions reduce convergence iterations.* (共轭方向减少了收敛迭代。)
▸ 搭配: conjugate gradient / conjugate direction / conjugate vector
▸ 同义: conjugate method | 反义: vanilla gradient
▸ 相关术语: gradient descent, optimization, convergence

### 316. constraint /kənˈstreɪnt/
**n.** 约束 *Constrained optimization handles inequality and equality constraints.* (约束优化处理不等式和等式约束。)*Trust region constraints bound policy updates.* (信任区域约束限制策略更新。)
▸ 搭配: constraint optimization / constraint satisfaction / constraint learning
▸ 同义: restriction, limitation | 反义: unconstrained
▸ 相关术语: optimization, Lagrange multiplier, constraint

### 317. continuous /kənˈtɪnjuəs/
**adj.** 连续的 *Continuous optimization handles smooth parameter spaces.* (连续优化处理平滑的参数空间。)*Continuous relaxation converts discrete problems to tractable forms.* (连续松弛将离散问题转换为易处理的形式。)
▸ 搭配: continuous optimization / continuous space / continuous relaxation
▸ 同义: smooth | 反义: discrete
▸ 相关术语: optimization, relaxation, smoothness

### 318. convergence /kənˈvɜːrdʒəns/
**n.** 收敛 *Convergence rate determines optimization speed.* (收敛速率决定了优化速度。)*Convergence guarantees depend on loss function properties.* (收敛保证取决于损失函数属性。)
▸ 搭配: convergence guarantee / convergence rate / convergence criterion
▸ 同义: stabilization | 反义: divergence
▸ 相关术语: optimization, stability, learning

### 319. convex /ˈkɑːnvɛks/
**adj.** 凸的 *Convex optimization problems have global optima.* (凸优化问题有全局最优解。)*Non-convex deep learning requires careful initialization.* (非凸深度学习需要谨慎初始化。)
▸ 搭配: convex optimization / convex function / convex set
▸ 同义: bowl-shaped | 反义: non-convex
▸ 相关术语: optimization, global optimum, loss landscape

### 320. coordinate descent /koʊˈɔːrdɪnət ˈdɛsɛnt/
**n.** 坐标下降 *Coordinate descent optimizes one variable at a time.* (坐标下降每次优化一个变量。)*Cyclic coordinate descent converges to local minima.* (循环坐标下降收敛到局部最小值。)
▸ 搭配: coordinate descent / cyclic descent / alternating descent
▸ 同义: block descent | 反义: full gradient descent
▸ 相关术语: optimization, gradient descent, convergence

### 321. covariance /koʊˈvɛriəns/
**n.** 协方差 *Covariance matrices quantify variable dependencies.* (协方差矩阵量化了变量依赖关系。)*Diagonal covariance assumes feature independence.* (对角协方差假设特征独立。)
▸ 搭配: covariance matrix / covariance function / covariance estimation
▸ 同义: dependency measure | 反义: independence
▸ 相关术语: correlation, matrix, statistics

### 322. critical /ˈkrɪtɪkəl/
**adj.** 临界的 *Critical points include minima, maxima, and saddle points.* (临界点包括最小值、最大值和鞍点。)*Critical analysis identifies key aspects of model behavior.* (关键分析识别了模型行为的关键方面。)
▸ 搭配: critical point / critical analysis / critical thinking
▸ 同义: crucial, key | 反义: non-critical
▸ 相关术语: optimization, gradient, saddle point

### 323. cross-entropy /ˌkrɔːs ˈɛntrəpi/
**n.** 交叉熵 *Cross-entropy loss for classification measures prediction quality.* (用于分类的交叉熵损失测量预测质量。)*Categorical cross-entropy handles multi-class problems.* (分类交叉熵处理多类问题。)
▸ 搭配: cross-entropy loss / categorical cross-entropy / binary cross-entropy
▸ 同义: log loss | 反义: —
▸ 相关术语: loss function, entropy, KL divergence

### 324. curvature /ˈkɜːrvətʃər/
**n.** 曲率 *Curvature of loss landscape affects optimization difficulty.* (损失景观的曲率影响优化难度。)*Second-order methods exploit curvature information.* (二阶方法利用曲率信息。)
▸ 搭配: loss curvature / Hessian curvature / curvature information
▸ 同义: bending, curvedness | 反义: flatness
▸ 相关术语: Hessian, second-order, optimization

### 325. decision boundary /dɪˈsɪʒən ˈbaʊndəri/
**n.** 决策边界 *Decision boundaries separate different class regions.* (决策边界分离不同的类区域。)*Complex decision boundaries require deep networks.* (复杂的决策边界需要深层网络。)
▸ 搭配: decision boundary / classification boundary / separating hyperplane
▸ 同义: classification boundary | 反义: —
▸ 相关术语: classification, hyperplane, separability

### 326. decomposition /ˌdɛkəmˈpoʊzɪʃən/
**n.** 分解 *Matrix decomposition enables efficient computations.* (矩阵分解使高效计算成为可能。)*Bias-variance decomposition analyzes prediction error.* (偏差-方差分解分析预测误差。)
▸ 搭配: matrix decomposition / eigenvalue decomposition / SVD
▸ 同义: factorization, splitting | 反义: composition
▸ 相关术语: matrix, eigenvalue, SVD, QR

### 327. derivative /dɪˈrɪvətɪv/
**n.** 导数 *Derivatives quantify rate of change.* (导数量化了变化率。)*Partial derivatives enable gradient computation in backpropagation.* (偏导数在反向传播中实现梯度计算。)
▸ 搭配: partial derivative / derivative computation / gradient
▸ 同义: rate of change | 反义: integral
▸ 相关术语: gradient, backpropagation, calculus

### 328. descent /dɪˈsɛnt/
**n.** 下降 *Gradient descent iteratively moves toward minima.* (梯度下降迭代地朝向最小值移动。)*Descent direction determines optimization progress.* (下降方向确定了优化进展。)
▸ 搭配: gradient descent / descent direction / descent algorithm
▸ 同义: downward movement | 反义: ascent
▸ 相关术语: gradient, optimization, convergence

### 329. deterministic /ˌdɛtərˈmɪnɪstɪk/
**adj.** 确定性的 *Deterministic algorithms produce consistent results.* (确定性算法产生一致的结果。)*Deterministic sampling improves reproducibility.* (确定性采样改进了可复现性。)
▸ 搭配: deterministic algorithm / deterministic policy / deterministic behavior
▸ 同义: predictable, non-random | 反义: stochastic
▸ 相关术语: stochastic, randomness, reproducibility

### 330. diagonal /daɪˈæɡənəl/
**adj.** 对角线的 *Diagonal matrices have non-zero entries only on the diagonal.* (对角矩阵仅在对角线上有非零条目。)*Diagonal Gaussian assumes feature independence.* (对角高斯假设特征独立。)
▸ 搭配: diagonal matrix / diagonal approximation / diagonal covariance
▸ 同义: corner-to-corner | 反义: full matrix
▸ 相关术语: matrix, linear algebra, eigenvalue

### 331. differentiable /ˌdɪfəˈrenʃəbəl/
**adj.** 可微的 *Differentiable programming enables automatic differentiation.* (可微编程使自动微分成为可能。)*Non-differentiable functions prevent gradient computation.* (不可微函数阻止了梯度计算。)
▸ 搭配: differentiable function / differentiable programming / non-differentiable
▸ 同义: smooth | 反义: non-differentiable
▸ 相关术语: differentiation, gradient, smoothness

### 332. dimension /daɪˈmɛnʃən/
**n.** 维度 *High-dimensional spaces present optimization challenges.* (高维空间呈现优化挑战。)*Dimensionality reduction projects to lower spaces.* (降维投影到较低空间。)
▸ 搭配: dimensionality / dimension reduction / high-dimensional
▸ 同义: axis, feature | 反义: —
▸ 相关术语: dimensionality reduction, feature space, PCA

### 333. discrete /dɪˈskriːt/
**adj.** 离散的 *Discrete optimization handles categorical variables.* (离散优化处理分类变量。)*Discrete relaxation approximates discrete problems.* (离散松弛近似离散问题。)
▸ 搭配: discrete optimization / discrete space / discrete choice
▸ 同义: discontinuous | 反义: continuous
▸ 相关术语: optimization, categorical, combinatorial

### 334. distribution /ˌdɪstrɪˈbjuːʃən/
**n.** 分布 *Probability distributions model uncertainty.* (概率分布模型不确定性。)*Gaussian distribution approximates many phenomena.* (高斯分布近似许多现象。)
▸ 搭配: probability distribution / Gaussian distribution / distribution matching
▸ 同义: probability model | 反义: single point
▸ 相关术语: probability, Gaussian, density

### 335. divergence /daɪˈvɜːrdʒəns/
**n.** 散度 *KL divergence measures distribution differences.* (KL散度测量分布差异。)*Divergence of optimization indicates instability.* (优化的散度指示不稳定性。)
▸ 搭配: KL divergence / Jensen-Shannon divergence / distribution divergence
▸ 同义: difference measure | 反义: convergence
▸ 相关术语: KL divergence, distribution, information theory

### 336. domain /doʊˈmeɪn/
**n.** 域 *Domain adaptation addresses distribution shift between training and target.* (域适应解决了训练和目标之间的分布偏移。)*Source and target domains may have different distributions.* (源和目标域可能有不同的分布。)
▸ 搭配: domain adaptation / source domain / target domain
▸ 同义: application area | 反义: —
▸ 相关术语: domain shift, transfer learning, distribution adaptation

### 337. dual /ˈduːəl/
**adj.** 对偶的 *Dual problems provide alternative optimization formulations.* (对偶问题提供了替代的优化表述。)*Duality gap quantifies suboptimality.* (对偶间隙量化了次优性。)
▸ 搭配: dual problem / duality gap / primal-dual
▸ 同义: complementary | 反义: primal
▸ 相关术语: optimization, convex, Lagrange

### 338. dynamic programming /daɪˈnæmɪk ˈproʊɡræmɪŋ/
**n.** 动态规划 *Dynamic programming solves overlapping subproblems efficiently.* (动态规划有效地解决了重叠子问题。)*Bellman equations formulate dynamic programming problems.* (贝尔曼方程表述了动态规划问题。)
▸ 搭配: dynamic programming / DP formulation / recursive formulation
▸ 同义: optimal substructure | 反义: brute force
▸ 相关术语: recursion, Bellman equation, optimization

### 339. eigenvalue /ˈaɪɡənˌvæljuː/
**n.** 特征值 *Eigenvalues describe matrix scaling properties.* (特征值描述了矩阵缩放属性。)*Principal component analysis uses eigenvalues for dimensionality reduction.* (主成分分析使用特征值进行降维。)
▸ 搭配: eigenvalue / eigenvector / eigendecomposition
▸ 同义: characteristic value | 反义: —
▸ 相关术语: eigenvector, matrix, PCA

### 340. eigenvector /ˈaɪɡənˌvɛktər/
**n.** 特征向量 *Eigenvectors represent principal components in PCA.* (特征向量代表PCA中的主成分。)*Top eigenvectors capture most variance.* (顶部特征向量捕获了最大方差。)
▸ 搭配: eigenvector / principal component / eigendecomposition
▸ 同义: characteristic vector | 反义: —
▸ 相关术语: eigenvalue, PCA, matrix

### 341. empirical /ɪmˈpɪrɪkəl/
**adj.** 经验的 *Empirical risk minimization trains models on data.* (经验风险最小化在数据上训练模型。)*Empirical evaluation validates theoretical findings.* (经验评估验证了理论发现。)
▸ 搭配: empirical risk / empirical evaluation / empirical study
▸ 同义: data-based, practical | 反义: theoretical
▸ 相关术语: risk, evaluation, practical

### 342. entropy /ˈɛntrəpi/
**n.** 熵 *Entropy measures uncertainty in probability distributions.* (熵测量概率分布中的不确定性。)*Cross-entropy combines entropy with divergence measures.* (交叉熵结合了熵和散度测量。)
▸ 搭配: entropy / information entropy / entropy regularization
▸ 同义: uncertainty measure | 反义: certainty
▸ 相关术语: information theory, KL divergence, uncertainty

### 343. equation /ɪˈkweɪʒən/
**n.** 方程 *Optimization equations formalize objective functions.* (优化方程形式化了目标函数。)*Normal equations solve linear regression analytically.* (正规方程分析地求解了线性回归。)
▸ 搭配: equation system / differential equation / optimization equation
▸ 同义: mathematical statement | 反义: inequality
▸ 相关术语: linear regression, system, mathematics

### 344. error /ˈɛrər/
**n.** 误差 *Mean squared error is a common regression loss function.* (均方误差是常见的回归损失函数。)*Prediction error quantifies model performance.* (预测误差量化了模型性能。)
▸ 搭配: mean squared error (MSE) / prediction error / training error
▸ 同义: mistake, deviation | 反义: correctness
▸ 相关术语: loss function, evaluation, metric

### 345. Euclidean /juːˈklɪdiən/
**adj.** 欧几里得的 *Euclidean distance is commonly used in clustering.* (欧几里得距离通常用于聚类。)*Euclidean geometry underlies many machine learning algorithms.* (欧几里得几何支撑了许多机器学习算法。)
▸ 搭配: Euclidean distance / Euclidean metric / Euclidean space
▸ 同义: L2 distance | 反义: non-Euclidean
▸ 相关术语: distance metric, similarity, clustering

### 346. evaluation /ɪˌvæljuˈeɪʃən/
**n.** 评估 *Cross-validation evaluation assesses generalization.* (交叉验证评估评估泛化。)*Rigorous evaluation prevents overfitting detection.* (严格的评估防止了过拟合检测。)
▸ 搭配: cross-validation / model evaluation / performance evaluation
▸ 同义: assessment, testing | 反义: training
▸ 相关术语: validation, testing, generalization

### 347. expectation /ˌɛkspɛkˈteɪʃən/
**n.** 期望 *Expectation quantifies average outcomes.* (期望量化了平均结果。)*Expectation-maximization iteratively refines probabilistic models.* (期望最大化迭代地细化了概率模型。)
▸ 搭配: expected value / expectation maximization (EM) / conditional expectation
▸ 同义: average, mean | 反义: variance
▸ 相关术语: probability, statistics, EM algorithm

### 348. exploration /ˌɛkspləˈreɪʃən/
**n.** 探索 *Exploration in optimization prevents premature convergence.* (优化中的探索防止了过早收敛。)*Exploration-exploitation tradeoff is fundamental in learning.* (探索-利用权衡对于学习是基本的。)
▸ 搭配: exploration-exploitation / exploration strategy / search exploration
▸ 同义: discovery | 反义: exploitation
▸ 相关术语: exploitation, optimization, search

### 349. extrapolation /ˌɛkstrəpəˈleɪʃən/
**n.** 外推 *Extrapolation beyond training data range risks inaccuracy.* (超出训练数据范围的外推存在不准确的风险。)*Caution is needed when extrapolating from limited evidence.* (从有限证据外推时需要谨慎。)
▸ 搭配: extrapolation error / out-of-range prediction / beyond training
▸ 同义: extension beyond | 反义: interpolation
▸ 相关术语: generalization, distribution shift, robustness

### 350. extremum /ɪkˈstrɛməm/
**n.** 极值 *Finding global extrema is challenging in non-convex optimization.* (在非凸优化中找到全局极值很困难。)*Local extrema can trap optimization algorithms.* (局部极值可以困住优化算法。)
▸ 搭配: extremum / global extremum / local extremum
▸ 同义: extreme value, optimum | 反义: —
▸ 相关术语: optimization, minima, maxima

### 351. feasible /ˈfiːzəbəl/
**adj.** 可行的 *Feasible solutions satisfy all constraints.* (可行解满足所有约束。)*Feasibility checking ensures constraint satisfaction.* (可行性检查确保约束满足。)
▸ 搭配: feasible solution / feasible region / feasibility check
▸ 同义: viable, workable | 反义: infeasible
▸ 相关术语: constraint, optimization, solution

### 352. feedback /ˈfiːdbæk/
**n.** 反馈 *Feedback loops enable iterative improvement.* (反馈循环使迭代改进成为可能。)*Reinforcement learning uses reward feedback.* (强化学习使用奖励反馈。)
▸ 搭配: feedback loop / reward feedback / system feedback
▸ 同义: response, information | 反义: no feedback
▸ 相关术语: iteration, improvement, learning signal

### 353. first-order /ˈfɜːrst ˌɔːrdər/
**adj.** 一阶的 *First-order methods use gradients without second derivatives.* (一阶方法使用梯度而不使用二阶导数。)*First-order approximations linearize functions locally.* (一阶近似在本地线性化函数。)
▸ 搭配: first-order method / first-order approximation / first-order gradient
▸ 同义: gradient-based | 反义: second-order
▸ 相关术语: gradient, second-order, optimization

### 354. fitness /ˈfɪtnəs/
**n.** 适应度 *Fitness functions evaluate solution quality in evolutionary algorithms.* (适应度函数在进化算法中评估解决方案质量。)*Higher fitness indicates better solutions.* (更高的适应度表示更好的解决方案。)
▸ 搭配: fitness function / fitness evaluation / fitness selection
▸ 同义: quality measure | 反义: —
▸ 相关术语: evolutionary algorithm, objective function, selection

### 355. floor /flɔːr/
**n.** 下界 *Floor function returns the largest integer ≤ x.* (下界函数返回最大整数≤ x。)*Lower bounds establish optimization performance guarantees.* (下界建立了优化性能保证。)
▸ 搭配: floor function / lower bound / rounding down
▸ 同义: round down, lower | 反义: ceiling
▸ 相关术语: integer, rounding, mathematical function

### 356. flow /floʊ/
**n.** 流 *Normalizing flows transform complex distributions.* (规范化流变换复杂分布。)*Information flow through networks enables deep learning.* (通过网络的信息流使深度学习成为可能。)
▸ 搭配: normalizing flow / flow transformation / data flow
▸ 同义: streaming, propagation | 反义: stasis
▸ 相关术语: normalizing flow, distribution transformation, generative model

### 357. format /ˈfɔːrmæt/
**n.** 格式 *Data format specifications enable compatibility.* (数据格式规范使兼容性成为可能。)*Input format requirements affect data preprocessing.* (输入格式要求影响数据预处理。)
▸ 搭配: data format / input format / file format
▸ 同义: structure, specification | 反义: —
▸ 相关术语: data structure, specification, compatibility

### 358. forward /ˈfɔːrwərd/
**n.** 前向 *Forward pass computes outputs from inputs.* (前向传递从输入计算输出。)*Forward propagation initializes backpropagation.* (前向传播初始化反向传播。)
▸ 搭配: forward pass / forward propagation / forward computation
▸ 同义: forward computation | 反义: backward
▸ 相关术语: backpropagation, neural network, inference

### 359. Fourier /ˈfʊri.eɪ/
**n.** 傅里叶 *Fourier transforms decompose signals into frequencies.* (傅里叶变换将信号分解为频率。)*Fourier analysis underlies signal processing.* (傅里叶分析支撑了信号处理。)
▸ 搭配: Fourier transform / Fourier analysis / frequency domain
▸ 同义: frequency transformation | 反义: time domain
▸ 相关术语: frequency, signal processing, transform

### 360. fraction /ˈfrækʃən/
**n.** 分数 *Fraction of data in test set affects evaluation reliability.* (测试集中的数据分数影响评估可靠性。)*Fractional coordinates enable continuous optimization.* (分数坐标使连续优化成为可能。)
▸ 搭配: fraction / fractional value / test fraction
▸ 同义: part, proportion | 反义: whole
▸ 相关术语: proportion, ratio, measurement

### 361. function /ˈfʌŋkʃən/
**n.** 函数 *Loss functions measure prediction error.* (损失函数测量预测误差。)*Objective functions formalize optimization goals.* (目标函数形式化了优化目标。)
▸ 搭配: loss function / objective function / cost function
▸ 同义: mapping, operation | 反义: —
▸ 相关术语: optimization, mapping, mathematics

### 362. functional /ˈfʌŋkʃənəl/
**adj.** 函数型的 *Functional programming paradigms enable automatic differentiation.* (函数编程范例使自动微分成为可能。)*Functional models map inputs to outputs deterministically.* (函数模型将输入确定地映射到输出。)
▸ 搭配: functional programming / functional mapping / functional model
▸ 同义: operation-based | 反义: imperative
▸ 相关术语: programming paradigm, pure function, mapping

### 363. generalization /ˌdʒɛnərəlaɪˈzeɪʃən/
**n.** 泛化 *Generalization error measures test performance gap.* (泛化误差测量测试性能差距。)*Smaller generalization gaps indicate better model robustness.* (较小的泛化间隙表示更好的模型鲁棒性。)
▸ 搭配: generalization error / generalization bound / generalization gap
▸ 同义: adaptation ability | 反义: memorization
▸ 相关术语: overfitting, validation, performance

### 364. geometric /ˌdʒiːəˈmɛtrɪk/
**adj.** 几何的 *Geometric properties affect optimization landscapes.* (几何属性影响优化景观。)*Geometric interpretation visualizes high-dimensional spaces.* (几何解释可视化了高维空间。)
▸ 搭配: geometric property / geometric interpretation / geometric mean
▸ 同义: spatial, shape-related | 反义: algebraic
▸ 相关术语: geometry, visualization, space

### 365. Gibbs /ɡɪbz/
**n.** 吉布斯 *Gibbs sampling sequentially samples from conditional distributions.* (吉布斯采样从条件分布连续采样。)*Gibbs energy defines energy-based models.* (吉布斯能量定义了基于能量的模型。)
▸ 搭配: Gibbs sampling / Gibbs energy / Gibbs distribution
▸ 同义: sampling method | 反义: —
▸ 相关术语: MCMC, sampling, energy-based model

### 366. Gaussian /ˈɡaʊsiən/
**n.** 高斯 *Gaussian distributions are foundational in probability theory.* (高斯分布是概率论的基础。)*Gaussian processes provide uncertainty quantification.* (高斯过程提供了不确定性量化。)
▸ 搭配: Gaussian distribution / Gaussian process / Gaussian assumption
▸ 同义: normal distribution | 反义: non-Gaussian
▸ 相关术语: distribution, probability, uncertainty

### 367. global /ˈɡloʊbəl/
**adj.** 全局的 *Global optimization finds worldwide best solutions.* (全局优化找到全球最佳解决方案。)*Global minima are guaranteed only for convex functions.* (全局最小值仅对凸函数保证。)
▸ 搭配: global minimum / global optimum / global optimization
▸ 同义: worldwide | 反义: local
▸ 相关术语: optimization, minimum, convexity

### 368. glue /ɡluː/
**n.** 粘合 *Glue layers connect different network components.* (粘合层连接不同的网络组件。)*Attention mechanisms act as dynamic glue between features.* (注意力机制作为特征之间的动态粘合。)
▸ 搭配: glue layer / connection layer / linking mechanism
▸ 同义: connector, binder | 反义: separation
▸ 相关术语: connection, layer, integration

### 369. gradient /ˈɡreɪdiənt/
**n.** 梯度 *Gradients point toward increasing loss.* (梯度指向增加的损失。)*Gradient computation via chain rule enables backpropagation.* (通过链式法则的梯度计算使反向传播成为可能。)
▸ 搭配: gradient computation / gradient direction / gradient vector
▸ 同义: slope, direction | 反义: —
▸ 相关术语: backpropagation, chain rule, optimization

### 370. graph /ɡræf/
**n.** 图 *Computational graphs represent model structure.* (计算图表示模型结构。)*Knowledge graphs store relational information.* (知识图存储关系信息。)
▸ 搭配: computational graph / knowledge graph / graph structure
▸ 同义: network, diagram | 反义: —
▸ 相关术语: computation, network, structure

### 371. gravity /ˈɡrævɪti/
**n.** 重力 *Gravitational analogs inspire optimization algorithms.* (重力类似物启发了优化算法。)*Gravity centers influence cluster formation.* (重力中心影响簇形成。)
▸ 搭配: gravitational influence / mass center / gravitational field
▸ 同义: force, attraction | 反义: repulsion
▸ 相关术语: physics, force, algorithm design

### 372. greedy /ˈɡriːdi/
**adj.** 贪心的 *Greedy algorithms make locally optimal choices.* (贪心算法做出局部最优的选择。)*Greedy heuristics often produce reasonable approximations.* (贪心启发式通常产生合理的近似。)
▸ 搭配: greedy algorithm / greedy choice / greedy approach
▸ 同义: locally optimal | 反义: global optimization
▸ 相关术语: algorithm, approximation, heuristic

### 373. ground truth /ɡraʊnd ˈtruːθ/
**n.** 地真标签 *Ground truth labels are correct annotations.* (地真标签是正确的注释。)*Models are evaluated against ground truth.* (模型针对地真标签进行评估。)
▸ 搭配: ground truth label / annotation / reference standard
▸ 同义: correct label, reference | 反义: prediction, estimate
▸ 相关术语: annotation, label, evaluation

### 374. group /ɡruːp/
**n.** 组 *Group convolution reduces parameter count.* (组卷积减少了参数数量。)*Grouped batch normalization normalizes within groups.* (组批量归一化在组内进行规范化。)
▸ 搭配: group convolution / grouped normalization / parameter group
▸ 同义: set, collection | 反义: —
▸ 相关术语: convolution, normalization, parameter

### 375. guarantee /ˌɡærənˈtiː/
**n.** 保证 *Convergence guarantees depend on learning rates.* (收敛保证取决于学习速率。)*Theoretical guarantees justify algorithm selection.* (理论保证证明了算法选择的合理性。)
▸ 搭配: convergence guarantee / performance guarantee / theoretical guarantee
▸ 同义: assurance, promise | 反义: no guarantee
▸ 相关术语: convergence, theory, performance

### 376. hamiltonian /ˌhæməlˈtoʊniən/
**n.** 哈密顿 *Hamiltonian mechanics inspire physics-informed neural networks.* (哈密顿力学激发了物理信息神经网络。)*Hamiltonian systems conserve energy.* (哈密顿系统守恒能量。)
▸ 搭配: Hamiltonian mechanics / Hamiltonian path / energy conservation
▸ 同义: energy system | 反义: non-conservative
▸ 相关术语: physics, mechanics, energy

### 377. harmony /ˈhɑːrmoʊni/
**n.** 和谐 *Harmony in design balances multiple objectives.* (设计的和谐平衡了多个目标。)*Harmonic functions solve Laplace's equation.* (调和函数解拉普拉斯方程。)
▸ 搭配: harmonic function / harmonic balance / multi-objective harmony
▸ 同义: balance, agreement | 反义: conflict
▸ 相关术语: balance, objective, physics

### 378. Hessian /ˈhɛʃən/
**n.** 海塞矩阵 *Hessian matrices contain second partial derivatives.* (海塞矩阵包含二阶偏导数。)*Newton methods utilize Hessian curvature information.* (牛顿方法利用了海塞曲率信息。)
▸ 搭配: Hessian matrix / Hessian computation / second-order
▸ 同义: second-order information | 反义: first-order
▸ 相关术语: second-order, curvature, Newton method

### 379. hidden /ˈhɪdən/
**adj.** 隐藏的 *Hidden variables model unobserved factors.* (隐变量模型了未观察因素。)*Hidden layer representations learn abstract features.* (隐层表示学习了抽象特征。)
▸ 搭配: hidden variable / hidden state / hidden layer
▸ 同义: latent, unobserved | 反义: observable
▸ 相关术语: latent variable, hidden layer, representation

### 380. hinge /hɪndʒ/
**n.** 铰链 *Hinge loss encourages margin-based classification.* (铰链损失鼓励基于边界的分类。)*Hinge loss zeros at correct predictions with sufficient margin.* (铰链损失在具有足够边界的正确预测处为零。)
▸ 搭配: hinge loss / margin loss / support vector
▸ 同义: loss function | 反义: cross-entropy
▸ 相关术语: loss function, SVM, margin

### 381. histogram /ˈhɪstəɡræm/
**n.** 直方图 *Histograms visualize data distributions.* (直方图可视化了数据分布。)*Histogram equalization improves image contrast.* (直方图均衡改进了图像对比度。)
▸ 搭配: histogram / distribution histogram / histogram equalization
▸ 同义: frequency plot | 反义: —
▸ 相关术语: visualization, distribution, frequency

### 382. homogeneous /ˌhoʊməˈdʒiːniəs/
**adj.** 齐次的 *Homogeneous coordinates enable projective transformations.* (齐次坐标使射影变换成为可能。)*Homogeneous equation solutions form vector spaces.* (齐次方程解形成向量空间。)
▸ 搭配: homogeneous coordinate / homogeneous equation / homogeneous space
▸ 同义: uniform | 反义: heterogeneous
▸ 相关术语: coordinate system, transformation, linear algebra

### 383. hyperplane /ˈhaɪpərˌpleɪn/
**n.** 超平面 *Hyperplanes separate classes in linear classifiers.* (超平面在线性分类器中分离类。)*Support vector machines find optimal hyperplanes.* (支持向量机找到了最优超平面。)
▸ 搭配: hyperplane / decision hyperplane / separating hyperplane
▸ 同义: boundary | 反义: decision boundary
▸ 相关术语: SVM, classification, linear separation

### 384. hyperparameter /ˌhaɪpərˈpærəmɪtər/
**n.** 超参数 *Hyperparameter values control learning dynamics.* (超参数值控制了学习动力学。)*Grid search systematically optimizes hyperparameters.* (网格搜索系统地优化了超参数。)
▸ 搭配: hyperparameter tuning / hyperparameter optimization / grid search
▸ 同义: configuration parameter | 反义: parameter
▸ 相关术语: tuning, optimization, learning rate

### 385. hypothesis /haɪˈpɑːθəsɪs/
**n.** 假设 *Hypothesis functions map inputs to outputs.* (假设函数将输入映射到输出。)*Hypothesis space restricts learnable functions.* (假设空间限制了可学习的函数。)
▸ 搭配: hypothesis function / hypothesis space / null hypothesis
▸ 同义: assumption, model | 反义: conclusion
▸ 相关术语: learning, model, function

### 386. identical /aɪˈdɛntɪkəl/
**adj.** 相同的 *Identical operations can be optimized away.* (相同的操作可以被优化。)*Identical weight sharing reduces parameters.* (相同的权重共享减少了参数。)
▸ 搭配: identical operation / identical parameter / identical value
▸ 同义: same, equivalent | 反义: different
▸ 相关术语: equivalence, optimization, simplification

### 387. identity /aɪˈdɛntɪti/
**n.** 恒等式 *Identity matrix preserves values when multiplied.* (恒等矩阵在相乘时保留值。)*Identity mapping enables residual connections.* (恒等映射使残差连接成为可能。)
▸ 搭配: identity matrix / identity function / residual identity
▸ 同义: unchanged operation | 反义: transformation
▸ 相关术语: matrix, transformation, residual

### 388. implicit /ɪmˈplɪsɪt/
**adj.** 隐式的 *Implicit differentiation enables gradient computation.* (隐式微分使梯度计算成为可能。)*Implicit models capture complex dynamics.* (隐式模型捕获了复杂动力学。)
▸ 搭配: implicit differentiation / implicit function / implicit layer
▸ 同义: indirect, hidden | 反义: explicit
▸ 相关术语: differentiation, gradient, neural ODE

### 389. implication /ˌɪmpləˈkeɪʃən/
**n.** 含义 *Theoretical implication guides practical application.* (理论含义指导实践应用。)*Architectural choices have design implications.* (架构选择有设计含义。)
▸ 搭配: implication / practical implication / theoretical implication
▸ 同义: consequence, inference | 反义: irrelevance
▸ 相关术语: consequence, inference, application

### 390. importance /ɪmˈpɔːrtəns/
**n.** 重要性 *Importance weighting adjusts for distribution mismatch.* (重要性加权调整了分布不匹配。)*Feature importance identifies influential variables.* (特征重要性识别了有影响力的变量。)
▸ 搭配: importance weight / importance sampling / feature importance
▸ 同义: significance, relevance | 反义: insignificance
▸ 相关术语: sampling, feature, weighting

### 391. impulse /ˈɪmpʌls/
**n.** 冲量 *Impulse response characterizes system dynamics.* (冲量响应表征了系统动力学。)*Impulse noise corrupts training data.* (脉冲噪声腐蚀了训练数据。)
▸ 搭配: impulse response / impulse function / impulse noise
▸ 同义: sudden force | 反义: gradual change
▸ 相关术语: signal processing, noise, dynamics

### 392. improvement /ɪmˈpruːvmənt/
**n.** 改进 *Continuous improvement drives model development.* (持续改进驱动了模型开发。)*Incremental improvements accumulate to significant gains.* (增量改进积累成显著收益。)
▸ 搭配: performance improvement / continuous improvement / incremental gain
▸ 同义: advancement, enhancement | 反义: deterioration
▸ 相关术语: performance, optimization, enhancement

### 393. in-place /ˌɪn ˈpleɪs/
**adj.** 原位的 *In-place operations modify data without copies.* (原位操作在不复制的情况下修改数据。)*In-place updates improve memory efficiency.* (原位更新改进了内存效率。)
▸ 搭配: in-place operation / in-place modification / memory-efficient
▸ 同义: direct modification | 反义: out-of-place
▸ 相关术语: memory efficiency, optimization, computational

### 394. inactive /ɪnˈæktɪv/
**adj.** 不活跃的 *Inactive neurons are masked by dropout.* (不活跃的神经元被dropout掩盖。)*Inactive parameters reduce effective model capacity.* (不活跃的参数减少了有效模型容量。)
▸ 搭配: inactive neuron / inactive parameter / inactive unit
▸ 同义: dormant, disabled | 反义: active
▸ 相关术语: neuron, dropout, activation

### 395. incentive /ɪnˈsɛntɪv/
**n.** 激励 *Reward incentives guide agent behavior.* (奖励激励指导了代理行为。)*Loss incentives encourage model optimization.* (损失激励鼓励了模型优化。)
▸ 搭配: reward incentive / optimization incentive / behavioral incentive
▸ 同义: motivation, reward | 反义: disincentive
▸ 相关术语: reward, motivation, behavioral

### 396. incoherence /ˌɪnkoʊˈhɪrəns/
**n.** 不连贯 *Incoherence in predictions indicates poor model quality.* (预测中的不连贯表示模型质量差。)*Reducing incoherence improves consistency.* (减少不连贯改进了一致性。)
▸ 搭配: prediction incoherence / consistency violation / contradiction
▸ 同义: inconsistency, contradiction | 反义: coherence
▸ 相关术语: consistency, quality, prediction

### 397. incomplete /ˌɪnkəmˈpliːt/
**adj.** 不完整的 *Incomplete data requires imputation strategies.* (不完整的数据需要插补策略。)*Incomplete graphs have missing edges.* (不完整的图有缺失的边。)
▸ 搭配: incomplete data / missing values / incomplete graph
▸ 同义: partial, unfinished | 反义: complete
▸ 相关术语: missing data, imputation, data quality

### 398. inconsistency /ˌɪnkənˈsɪstənsi/
**n.** 不一致 *Inconsistency in labels undermines model performance.* (标签中的不一致削弱了模型性能。)*Detecting inconsistencies improves data quality.* (检测不一致性改进了数据质量。)
▸ 搭配: label inconsistency / prediction inconsistency / logical inconsistency
▸ 同义: contradiction, conflict | 反义: consistency
▸ 相关术语: data quality, contradiction, verification

### 399. incorrect /ˌɪnkəˈrɛkt/
**adj.** 不正确的 *Incorrect predictions indicate model learning failure.* (不正确的预测表示模型学习失败。)*Identifying incorrect examples helps debugging.* (识别不正确的示例有助于调试。)
▸ 搭配: incorrect prediction / incorrect label / error detection
▸ 同义: wrong, inaccurate | 反义: correct
▸ 相关术语: prediction, error, debugging

### 400. incremental /ˌɪnkrəˈmɛntəl/
**n.** 增量 *Incremental learning adapts to streaming data.* (增量学习适应流数据。)*Incremental updates reduce computational cost.* (增量更新减少了计算成本。)
▸ 搭配: incremental learning / incremental update / incremental gradient
▸ 同义: gradual, progressive | 反义: batch learning
▸ 相关术语: online learning, streaming, adaptation


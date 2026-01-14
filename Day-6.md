Welcome to the MyProject wiki!

<html>
<body>
<!--StartFragment--><h1>ML Classification Algorithms</h1>
<h2>1. Classification (분류)</h2>
<ul>
<li>Classification은 <strong>지도학습(supervised machine learning)</strong> 과제</li>
<li>모델은 라벨이 붙은 예시(labeled examples)를 기반으로,</li>
<li>입력을 <strong>여러 개의 이산 범주(discrete categories), 즉 클래스(classes)</strong> 중 하나로 할당(assign)하도록 학습함</li>
</ul>
<p><img width="1210" height="522" alt="image" src="https://github.com/user-attachments/assets/2c3aec21-2e08-42e0-96c6-b063da4ceba1" /></p>
<ul>
<li>
<p>Labeled Data와 Labels (정답 라벨)로 Model Training을 함</p>
</li>
<li>
<p>→ 이후 Test Data가 들어오면 모델이 prediction을 통해 dog/cat처럼 클래스를 출력함</p>
</li>
<li>
<p>Goal : 입력 특징(<strong>input features X</strong>)에서 클래스 라벨(<strong>class labels y</strong>)로 가는 매핑(mapping)을 학습함</p>
</li>
<li>
<p>라벨이 붙은 훈련 데이터가 필요함</p>
</li>
<li>
<p><strong>Output</strong>: 연속값이 아니라 <strong>이산 클래스(discrete class)</strong> 출력</p>
<ul>
<li>ex) <strong>walk / run / sit</strong></li>
</ul>
</li>
<li>
<p><strong>Common applications(대표 활용처)</strong></p>
<ul>
<li><strong>Human Activity Recognition (IMU)</strong>: IMU 센서로 사람 동작 분류</li>
<li>Gesture recognition: 제스처 인식</li>
<li>Fault detection: 고장/이상 탐지</li>
<li>Audio / image classification: 오디오/이미지 분류</li>
</ul>
</li>
</ul>
<h2>2. Classification Pipeline</h2>
<p><img width="634" height="248" alt="image" src="https://github.com/user-attachments/assets/6eb672b1-85fd-4509-91f2-67ac83054683" /></p>
<ul>
<li>
<p><strong>Data collection</strong>: 데이터 수집(센서, 로그, 데이터셋 등)</p>
</li>
<li>
<p><strong>Feature extraction</strong>: 특징 추출</p>
<ul>
<li>통계적(statistical), 스펙트럼(spectral), 임베딩(embeddings) 등</li>
</ul>
</li>
<li>
<p><strong>Dataset을 Train / validation / test split으로 분리</strong>: 훈련/검증/테스트 데이터 분리</p>
</li>
<li>
<p>Model training</p>
</li>
<li>
<p><strong>Evaluation metrics(평가지표)</strong></p>
<ul>
<li>Accuracy</li>
<li>Precision / Recall</li>
<li>Confusion Matrix</li>
<li>F1-score</li>
</ul>
</li>
<li>
<p><strong>Deployment(배포)</strong></p>
<ul>
<li>Edge / Cloud 환경에 배포</li>
</ul>
</li>
<li>
<p>ex) 보행 단계 = 분류 대상 클래스</p>
</li>
</ul>
<p><img width="432" height="164" alt="image" src="https://github.com/user-attachments/assets/6013d635-c43e-4953-be7e-94bf3d5760be" /></p>
<ul>
<li>Gait Cycle(보행 주기)
<ul>
<li>
<p>한 발이 <strong>땅에 닿는 순간부터(Heel Strike)</strong></p>
<p>다시 <strong>같은 발이 땅에 닿을 때까지</strong>의 <strong>한 주기</strong></p>
</li>
<li>
<p>사람의 걷기를 <strong>구조적으로 분해</strong>한 개념</p>
</li>
</ul>
</li>
</ul>
<h2>3. Decision Tree (DT)</h2>
<p><img width="604" height="492" alt="image" src="https://github.com/user-attachments/assets/2c1ef208-c47e-4826-9ee5-cfc901702356" /></p>
<ul>
<li>
<p><strong>Tree-structured model</strong>: 트리 구조 모델</p>
</li>
<li>
<p><strong>if–else rules</strong> 기반으로 동작(조건문처럼)</p>
</li>
<li>
<p>데이터는 feature threshold(특징 임계값)로 분리됨</p>
</li>
<li>
<p><strong>Nodes(노드)</strong>: 결정 규칙(decision rules)</p>
</li>
<li>
<p><strong>Leaves(리프/잎)</strong>: 최종 클래스 라벨(class labels)</p>
</li>
<li>
<p><strong>Popular splitting criteria(대표 분할 기준)</strong></p>
<ul>
<li><strong>Gini impurity(지니 불순도)</strong></li>
<li><strong>Entropy (Information Gain)</strong>: 엔트로피(정보이득)</li>
</ul>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>이해/시각화 쉬움</li>
<li>feature scaling(표준화/정규화) 필요 없음</li>
<li>추론이 빠름 → 임베디드(embedded) 환경에 좋음</li>
</ul>
</li>
<li>
<p><strong>Limitations</strong></p>
<ul>
<li>노이즈 많은 데이터에서 <strong>과적합(overfitting)</strong> 잘 됨</li>
<li>데이터가 조금만 바뀌어도 트리가 크게 변할 수 있어 <strong>불안정(unstable)</strong></li>
</ul>
</li>
</ul>
<h2>4. Random Forest (RF)</h2>
<p><img width="609" height="428" alt="image" src="https://github.com/user-attachments/assets/39cfc11f-9bcb-4cb5-9c22-d8353f20eecb" /></p>
<ul>
<li>
<p><strong>랜덤 포레스트</strong>는 여러 개의 결정트리(ensemble of multiple decision trees)를 결합한 앙상블 모델</p>
</li>
<li>
<p>각 트리는:</p>
<ul>
<li>데이터의 랜덤 부분집합(random subset of data)으로 학습</li>
<li>특징도 랜덤 부분집합(random subset of features)만 사용</li>
</ul>
</li>
<li>
<p><strong>Final prediction = majority vote</strong></p>
<ul>
<li>최종 예측은 다수결(투표)로 결정</li>
</ul>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>정확도 높음</li>
<li>결정트리 단점인 과적합을 줄여줌</li>
<li>센서 데이터에도 잘 동작</li>
</ul>
</li>
<li>
<p><strong>Limitations</strong></p>
<ul>
<li>모델이 커져서 메모리 사용량 증가</li>
<li>단일 트리보다 해석이 어려움</li>
</ul>
</li>
</ul>
<h2>5. Support Vector Machine (SVM)</h2>
<p><img width="652" height="438" alt="image" src="https://github.com/user-attachments/assets/ba6346cb-210b-4f74-8306-954e5c7ecb3c" /></p>
<ul>
<li>
<p>SVM은 클래스를 나누는 최적 분리 초평면(optimal separating hyperplane)을 찾음</p>
</li>
<li>
<p>클래스 간 마진(margin)을 최대화하는 방향으로 경계를 결정</p>
</li>
<li>
<p><strong>kernel functions(커널 함수)</strong> 사용 가능:</p>
<ul>
<li>Linear(선형)</li>
<li>Polynomial(다항)</li>
<li>RBF (Gaussian)(가우시안 RBF)</li>
</ul>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>작은 데이터셋에서 성능이 강한 편</li>
<li>고차원(high-dimensional)에서 효과적</li>
</ul>
</li>
<li>
<p><strong>Limitations</strong></p>
<ul>
<li>파라미터 튜닝에 민감</li>
<li>큰 데이터셋에서는 계산비용이 큼</li>
<li>실시간 임베디드 추론엔 덜 적합</li>
</ul>
</li>
</ul>
<h2>6. Multi-Layer Perceptron (MLP NN)</h2>
<p><img width="606" height="298" alt="image" src="https://github.com/user-attachments/assets/ddca16e4-ebe2-416f-80df-868cfeb17f29" /></p>
<ul>
<li>
<p>MLP는 <strong>완전연결(fully connected)</strong> 구조의 <strong>피드포워드 신경망(feed-forward neural network)</strong></p>
</li>
<li>
<p>구성:</p>
<ul>
<li>Input layer</li>
<li>1개 이상의 hidden layers</li>
<li>Output layer</li>
</ul>
</li>
<li>
<p><strong>비선형(nonlinear) 결정경계</strong>를 학습 가능</p>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>매우 유연함</li>
<li>복잡한 특징 상호작용(feature interactions)을 학습 가능</li>
<li>딥러닝의 기반</li>
</ul>
</li>
<li>
<p><strong>Limitations</strong></p>
<ul>
<li>더 많은 데이터 필요</li>
<li>튜닝이 까다로움</li>
<li>해석이 어려움</li>
</ul>
</li>
</ul>
<h2>7. Backopagation in Neural Networks</h2>
<p><img width="632" height="364" alt="image" src="https://github.com/user-attachments/assets/fa970080-0dd4-4289-a6e2-ee550d52be69" /></p>
<ul>
<li>
<p>역전파는 신경망을 학습시키는 알고리즘</p>
</li>
<li>
<p>각 가중치(weight)가 예측 오차에 얼마나 기여했는지 계산</p>
</li>
<li>
<p>경사하강법(gradient descent)으로 가중치를 업데이트해 loss를 최소화</p>
</li>
<li>
<p><strong>Two phases of training(학습 2단계)</strong></p>
<ol>
<li><strong>Forward propagation(순전파)</strong></li>
</ol>
<ul>
<li>입력 특징 → 은닉층 → 출력</li>
<li>예측값 <strong>ŷ(와이햇)</strong> 생성</li>
</ul>
<ol>
<li><strong>Backward propagation(역전파)</strong></li>
</ol>
<ul>
<li>loss 계산: <strong>L(y, ŷ)</strong></li>
<li>오차를 뒤로 전파</li>
<li>gradient로 weight 업데이트</li>
</ul>
</li>
</ul>
<h2>8. ML Dataset Modeling</h2>
<p><img width="944" height="688" alt="image" src="https://github.com/user-attachments/assets/96aca8d6-07b5-4ee0-8e1a-7cd73efe4b6e" /></p>
<ul>
<li>Original Dataset(전체 데이터)에서
<ul>
<li>→ Training set / Validation set / Test set로 나눔</li>
</ul>
</li>
<li>Training은 학습에 쓰고,</li>
<li>Validation은 튜닝/평가 과정에 쓰고,</li>
<li>Test set은 최종 성능 추정(final performance estimate)에 씀</li>
</ul>
<h2>9. Holdout Validation(Train/Test split)</h2>
<p><img width="731" height="376" alt="image" src="https://github.com/user-attachments/assets/bb490db9-2c1f-4933-b05f-dce8d71113e9" /></p>
<ul>
<li>
<p>데이터셋을 2개의 분리된 부분으로 나눔</p>
<ul>
<li>Training set: 모델 학습(예: 70–80%)</li>
<li>Test set: 성능 평가(예: 20–30%)</li>
</ul>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>간단하고 빠름</li>
<li>큰 데이터셋에 유용</li>
</ul>
</li>
<li>
<p><strong>Disadvantages</strong></p>
<ul>
<li>분할 방식에 따라 결과가 달라지는 분산(variance)이 큼</li>
</ul>
</li>
</ul>
<h2>10. K-Fold Cross Validation</h2>
<p><img width="588" height="378" alt="image" src="https://github.com/user-attachments/assets/483e11ac-a464-40e5-b81e-6700911e5152" /></p>
<ul>
<li>
<p>데이터를 K개의 동일 크기 fold로 나눔(보통 K=5 또는 10)</p>
</li>
<li>
<p>반복마다:</p>
<ul>
<li>1개 fold는 validation</li>
<li>나머지 K-1 fold는 training</li>
</ul>
</li>
<li>
<p>이 과정을 K번 반복(매번 validation fold가 바뀜)</p>
</li>
<li>
<p>최종 성능 = K번 validation 점수 평균</p>
</li>
<li>
<p><strong>Advantages</strong></p>
<ul>
<li>variance 감소</li>
<li>성능 추정이 더 신뢰 가능</li>
</ul>
</li>
<li>
<p><strong>Disadvantages</strong></p>
<ul>
<li>K번 학습해야 해서 계산비용 큼</li>
<li>큰 모델/큰 데이터에서 느림</li>
</ul>
</li>
<li>
<p><strong>Variations (변형)</strong></p>
<ul>
<li>순수 K-Fold는 별도 test set이 없을 수 있음</li>
<li>Best practice: 최종 holdout test set을 따로 두고(K-fold 동안 절대 안 건드림) 마지막에 평가</li>
</ul>
</li>
</ul>
<h2>11. Time series 데이터에서 고려할 점</h2>

Scheme | Order 보존 | Drift 대응 | 계산량 | Best For
-- | -- | -- | -- | --
Holdout Split | ✅ | ❌ | Low | 크고 안정적인 데이터
Expanding Window | ✅ | ⚠️ Partial | Medium | 주기적 재학습
Sliding / Rolling Window | ✅ | ✅ | Medium | 비정상(non-stationary) 데이터
Walk-Forward Validation | ✅ | ✅ | High | 단기 예측
Time Series CV (Blocked) | ✅ | ❌ | Medium | 하이퍼파라미터 튜닝
Nested CV | ✅ | ⚠️ Partial | Very High | 공정한 평가 + 튜닝


<ul>
<li>시계열은 순서(order)가 중요하고 드리프트(drift)가 있을 수 있어 분할 방식이 다름</li>
<li>예: holdout split은 순서 보존이 안 될 수 있음</li>
<li>expanding/sliding window, walk-forward validation 같은 방식이 더 적합한 경우가 많음</li>
<li>nested CV는 공정한 평가+튜닝에 좋지만 계산량이 매우 큼</li>
</ul>
<h2>12. Sampling</h2>
<ul>
<li>
<p>ex) 데이터가 A 70%, B 30%면 분할할 때 불균형(imbalance)이 심해지지 않게 주의</p>
</li>
<li>
<p><strong>Random Sampling</strong>: 기본, iid 가정
→ <code>train_test_split(... shuffle=True)</code></p>
</li>
<li>
<p><strong>Stratified Sampling</strong>: 분류/불균형 데이터에서 라벨 비율 유지
→ <code>train_test_split(... stratify=y)</code></p>
</li>
<li>
<p><strong>Cluster / Group Sampling</strong>: 환자/기계처럼 그룹 단위일 때 섞이면 누수 발생
→ <code>GroupKFold</code>, <code>GroupShuffleSplit</code></p>
</li>
<li>
<p><strong>Group-wise CV</strong>: 한 그룹 샘플이 train/test에 동시에 들어가면 안 됨
→ <code>LeaveOneGroupOut</code> 등</p>
</li>
<li>
<p><strong>Time Series Splits</strong>: 순서 때문에 셔플 금지
→ <code>TimeSeriesSplit</code></p>
</li>
<li>
<p><strong>Nested CV</strong>: 모델 선택 + 최종 평가
→ outer/inner CV</p>
</li>
<li>
<p><strong>Bootstrap Sampling</strong>: 신뢰구간/강건한 지표
→ <code>sklearn.utils.resample</code></p>
</li>
</ul>
<h2>13. Evaluation Metrics(분류 평가지표)</h2>
<p><img width="586" height="392" alt="image" src="https://github.com/user-attachments/assets/574e2392-e9dd-4595-a0a7-57dc35a148c0" /></p>
<ul>
<li>Accuracy: 전체적으로 맞춘 비율</li>
<li>Precision: 양성이라고 예측한 것 중 맞춘 비율(양성 예측의 정확성)</li>
<li>Recall: 실제 양성을 얼마나 놓치지 않고 찾는지(민감도)</li>
<li>F1-score: precision과 recall 균형</li>
<li>Confusion Matrix:
<ul>
<li>클래스별 성능을 보여줌</li>
<li>어떤 클래스끼리 헷갈리는지 패턴 확인 가능</li>
</ul>
</li>
</ul>
<h2>14. Precision/Recall/Accuracy/F1 공식</h2>
<ul>
<li>
<p><strong>Precision</strong></p>
<ul>
<li>양성으로 예측한 것 중 진짜 양성 비율</li>
<li>Precision = TP / (TP + FP)</li>
</ul>
</li>
<li>
<p><strong>Recall</strong></p>
<ul>
<li>실제 양성 중에서 맞게 양성으로 잡은 비율</li>
<li>Recall = TP / (TP + FN)</li>
</ul>
</li>
<li>
<p><strong>Accuracy</strong></p>
<ul>
<li>전체 샘플 중 맞춘 비율</li>
<li>Accuracy = (TP + TN) / (전체 샘플 수)</li>
</ul>
</li>
<li>
<p><strong>F1-score</strong></p>
<ul>
<li>precision과 recall의 <strong>조화평균(harmonic mean)</strong></li>
<li>둘 사이 균형을 나타냄</li>
</ul>
</li>
</ul>
<h2>15. Improving Metrics</h2>
<ul>
<li>
<p><strong>Precision 낮음(= FP 많음)</strong></p>
<ul>
<li>결정 임계값(threshold) 올리기</li>
<li>더 좋은 feature 선택</li>
<li>정규화(regularization)로 노이즈 줄이기</li>
</ul>
</li>
<li>
<p><strong>Recall 낮음(= FN 많음)</strong></p>
<ul>
<li>threshold 낮추기</li>
<li>소수 클래스 오버샘플링(SMOTE)</li>
<li>class weighting 적용</li>
</ul>
</li>
<li>
<p><strong>Accuracy 낮음</strong></p>
<ul>
<li>클래스 불균형 점검</li>
<li>리샘플링</li>
<li>일반화 개선(특징/튜닝)</li>
</ul>
</li>
<li>
<p><strong>F1 낮음</strong></p>
<ul>
<li>precision vs recall 중 뭐가 약한지 확인</li>
<li>threshold 조정</li>
<li>scoring을 F1로 잡고 튜닝</li>
</ul>
</li>
</ul>
<h2>16. Bias &amp; Variance(편향/분산)</h2>
<ul>
<li>
<p>bias/variance는 모델이 <strong>새로운 데이터에서 얼마나 잘할지</strong>와 관련</p>
</li>
<li>
<p><strong>Bias</strong></p>
<ul>
<li>예측과 정답 사이의 기대 차이(모델이 단순하면 bias 큼)</li>
</ul>
</li>
<li>
<p><strong>Variance</strong></p>
<ul>
<li>학습 데이터가 바뀔 때 모델이 얼마나 흔들리는지(모델이 복잡하면 variance 큼)</li>
</ul>
</li>
<li>
<p>High Bias = underfitting(학습 데이터에서도 못 맞춤)</p>
</li>
<li>
<p>High Variance = overfitting(학습 데이터는 잘 맞추는데 새 데이터에 약함)</p>
</li>
<li>
<p>Low Bias = 학습 데이터 잘 맞춤</p>
</li>
<li>
<p>Low Variance = 일반화 잘 됨</p>
</li>
</ul>
<h2>17. Other KPI(추가 지표)</h2>
<p><img width="584" height="430" alt="image" src="https://github.com/user-attachments/assets/735be823-af80-4423-b005-7474dc1e5442" /></p>
<ul>
<li><strong>ROC-AUC</strong>
<ul>
<li>랜덤하게 뽑은 양성을 음성보다 더 높은 점수로 랭킹할 확률</li>
<li>즉, 점수 기반 분류기의 구분 능력</li>
</ul>
</li>
</ul>
<p><img width="572" height="418" alt="image" src="https://github.com/user-attachments/assets/e58cbe4c-44c1-4799-8a1f-ef0896418d75" /></p>
<ul>
<li><strong>Log Loss</strong>
<ul>
<li>틀리는데 확신이 높은 예측을 더 크게 벌주는 오류 측정</li>
<li>분류에서 자주 쓰는 loss(이진이면 cross-entropy)</li>
</ul>
</li>
</ul>
<h2>18. Underfitting/Good fit/Overfitting</h2>
<h3>(1) Accuracy 그래프</h3>
<p><img width="1162" height="488" alt="image" src="https://github.com/user-attachments/assets/7293f04a-2d5a-485d-8ac4-76add7cfd7d5" /></p>
<ul>
<li>
<p>시간(epoch)이 지남에 따라 training/validation accuracy가 어떻게 변하는지로 상태 판단</p>
<ul>
<li>Underfit: 둘 다 낮음</li>
<li>Good fit: 둘 다 적당히 높고 gap이 크지 않음</li>
<li>Overfit: training은 높은데 validation이 낮음(일반화 실패)</li>
</ul>
</li>
<li>
<p>Accuracy 정의:</p>
<ul>
<li>Accuracy = (맞춘 예측 수) / (전체 예측 수)</li>
<li>분류에서만 해당(회귀 아님)</li>
</ul>
</li>
</ul>
<h3>(2) Loss 그래프</h3>
<p><img width="1140" height="486" alt="image" src="https://github.com/user-attachments/assets/4233bea8-4263-4ced-b5fe-43ddc7a13727" /></p>
<ul>
<li>
<p>accuracy 대신 loss로 봐도 같은 판단 가능</p>
<ul>
<li>Underfit: training/validation loss 둘 다 높음</li>
<li>Good fit: 둘 다 낮아짐</li>
<li>Overfit: training loss는 계속 낮아지는데 validation loss가 다시 올라감</li>
</ul>
<p>/</p>
</li>
<li>
<p>Loss 설명:</p>
<ul>
<li>loss function에서 계산되는 값(회귀는 MSE, 분류는 cross-entropy 등)</li>
<li>예측과 정답의 오차를 수치화</li>
<li>학습 목표는 loss 최소화</li>
</ul>
</li>
</ul>
<h2>19. Fix Overfitting / Underfitting(해결법)</h2>
<h3>(1) Overfitting(과적합)</h3>
<ul>
<li>증상: training accuracy 높고 test accuracy 낮음</li>
<li>해결:
<ul>
<li>모델 단순화(레이어 수 줄이기, 트리 깊이 줄이기)</li>
<li>정규화(L1/L2, dropout)</li>
<li>early stopping</li>
<li>data augmentation</li>
<li>cross-validation</li>
<li>노이즈 feature 제거</li>
</ul>
</li>
</ul>
<h3>(2) Underfitting(과소적합)</h3>
<ul>
<li>증상: training/test 둘 다 낮음</li>
<li>해결:
<ul>
<li>모델 복잡도 증가(더 깊은 트리, 더 많은 레이어)</li>
<li>더 유의미한 feature 추가</li>
<li>정규화 약하게</li>
<li>더 오래 학습(epochs 증가)</li>
<li>하이퍼파라미터 튜닝</li>
</ul>
</li>
</ul>
<!-- notionvc: 3b48ecfd-ff36-4f22-933a-8e360ecc0d0e --><!--EndFragment-->
</body>
</html>

---
# IMU 기반 5가지 동작 분류 실험

## 1. 실험 개요 (Overview)

- 본 실험의 목적은 **IMU(Inertial Measurement Unit) 센서로부터 수집된 가속도 및 자이로스코프 데이터를 이용하여 사용자의 동작을 분류**하는 것이다.
- 총 5가지 동작(updown, backforth, horizontalroll, verticalroll, stopped)을 대상으로 하였으며, 서로 다른 분류 알고리즘을 적용하여 **동작 분류 성능을 비교·분석**하였다.
- IMU 센서는 웨어러블 기기, 스마트 디바이스, 로봇 제어 등 다양한 응용 분야에서 활용되며, 본 실험은 이러한 응용을 위한 **기본적인 동작 인식 모델의 성능을 검증**하는 것을 목표로 한다.

## 2. 데이터 수집 및 전처리

- IMU 센서를 이용하여 각 동작을 수행하면서 가속도(ax, ay, az)와 각속도(gx, gy, gz) 데이터를 수집하였다.
- 각 동작은 CSV 파일 형태로 저장되었으며, 일부 파일에는 `--- NEW SESSION ---`과 같은 세션 구분 문구가 포함되어 있어 이를 제거한 후 데이터를 사용하였다.

- 전처리 과정에서는 다음과 같은 절차를 거쳤다.
    - 숫자형 센서 데이터(ax, ay, az, gx, gy, gz)만 추출
    - 결측값(NaN) 제거
    - 모든 동작 데이터를 하나의 데이터셋으로 통합
- 최종적으로 **총 62,773개의 샘플과 6개의 특징(feature)** 을 가진 데이터셋이 구성되었다.

## 3. 실험 방법

- 본 실험에서는 **거리 기반 분류 기법**을 중심으로 다음의 알고리즘을 적용하였다.
    - **Centroid 분류기**: 각 클래스의 평균 벡터와의 거리를 기준으로 분류
    - **k-Nearest Neighbors (k-NN)**: 주변 이웃 샘플과의 거리를 기반으로 분류
    
- 데이터는 학습 데이터와 테스트 데이터로 분할하여 모델을 학습한 뒤, **분류 정확도(Accuracy)** 와 **혼동행렬(Confusion Matrix)** 을 통해 성능을 평가하였다.
- 또한, 데이터 분포를 직관적으로 이해하기 위해 **PCA를 이용한 2차원 시각화**를 수행하였다.

## 4. 실험 결과

### 4.1 분류 정확도 비교

<p><img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/5695cdb4-a1d7-4cf8-829f-796cdde5bc82" /></p>
- 분류 정확도 비교 결과는 다음과 같다.
    - **Centroid 분류기**: 약 **94%**
    - **k-NN 분류기**: 약 **99%**
- k-NN 분류기는 Centroid 분류기에 비해 높은 정확도를 보였으며, 이는 단순히 클래스 평균과의 거리만을 사용하는 방식보다 **국소적인 데이터 분포 정보를 활용하는 방식이 더 효과적**임을 보여준다.

### 4.2 혼동행렬 분석 (Centroid 분류기)

<p><img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/575c87e4-e6a3-43e5-825c-2d677d245534" /></p>
- Centroid 분류기의 혼동행렬을 분석한 결과, 다음과 같은 특징이 관찰되었다.
    - **updown** 클래스는 데이터 수가 매우 많으며 대부분 정확히 분류되었다.
    - **horizontalroll**과 **verticalroll** 클래스 간에 일부 오분류가 발생하였다.
    - **backforth** 클래스는 여러 클래스와 혼동되는 경향을 보였다.
- 이는 회전 동작 간의 센서 패턴이 유사하여, **클래스 평균만으로는 완전한 분리가 어렵기 때문**으로 해석된다.

### 4.3 PCA 기반 데이터 분포 시각화

<p><img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/2691cf52-42e6-410d-b82c-bfdff311c3e5" /></p>
- PCA를 통해 전체 데이터를 2차원으로 축소하여 시각화한 결과, 다음과 같은 특성이 확인되었다.
    - 대부분의 데이터는 중심 영역에 밀집되어 분포
    - 일부 동작 클래스는 서로 겹쳐 분포하여 선형적으로 완전한 분리가 어려움
    - 특히 회전 동작(horizontalroll, verticalroll) 간 중첩이 두드러짐
- 이 결과는 **단순한 선형 경계보다는 국소적 거리 정보를 활용하는 분류 기법이 적합함**을 시각적으로 뒷받침한다.

## 5. 종합 논의 (Discussion)

- 본 실험을 통해 다음과 같은 결론을 도출할 수 있다.
    1. IMU 기반 동작 데이터는 전반적으로 **거리 기반 분류 알고리즘에 적합**한 특성을 가진다.
    2. Centroid 분류기는 계산량이 적고 단순하지만, 유사한 동작 간 구분에는 한계가 존재한다.
    3. k-NN 분류기는 데이터 분포를 보다 세밀하게 반영하여 높은 분류 성능을 보였다.
    4. PCA 시각화 결과는 클래스 간 완전한 분리가 어렵다는 점을 보여주며, **비선형 또는 국소 기반 분류 기법의 필요성**을 시사한다.

## 6. 결론

- 본 연구에서는 IMU 센서 데이터를 이용한 5가지 동작 분류 실험을 수행하였으며, 거리 기반 분류 기법의 효과를 확인하였다.
- 특히 k-NN 분류기는 높은 정확도를 기록하며 IMU 기반 동작 인식 문제에 적합한 방법임을 확인하였다.
- 향후 연구에서는 파일 단위 분할 또는 시간 윈도우 기반 특징 추출을 적용하여 **보다 일반화된 성능 평가**를 수행할 수 있을 것이다.
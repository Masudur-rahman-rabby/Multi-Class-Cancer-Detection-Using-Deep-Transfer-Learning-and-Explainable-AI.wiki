<html>
<body>
<!--StartFragment--><hr data-start="364" data-end="367">
<h1 data-start="369" data-end="438">Multi Class Cancer Detection Using Deep Transfer Learning and Explainable AI</h1>
<h2 data-start="440" data-end="454">1. Overview</h2>
<p data-start="456" data-end="784">This project presents a <strong data-start="480" data-end="556">deep learning–based framework for automated multi-class cancer detection</strong> using medical imaging data. The system is designed to classify images into <strong data-start="632" data-end="678">Blood Cancer, Lung Cancer, and Skin Cancer</strong> categories with high accuracy while maintaining <strong data-start="727" data-end="783">interpretability, robustness, and clinical relevance</strong>.</p>
<p data-start="786" data-end="1073">The research integrates <strong data-start="810" data-end="831">transfer learning</strong>, <strong data-start="833" data-end="858">two-stage fine-tuning</strong>, <strong data-start="860" data-end="891">advanced evaluation metrics</strong>, and <strong data-start="897" data-end="926">explainable AI (Grad-CAM)</strong> to ensure both performance and trustworthiness. A comparative analysis with ResNet50 further validates the effectiveness of the proposed approach.</p>
<hr data-start="1075" data-end="1078">
<h2 data-start="1080" data-end="1120">2. Motivation and Research Objectives</h2>
<h3 data-start="1122" data-end="1140">2.1 Motivation</h3>
<p data-start="1142" data-end="1304">Cancer diagnosis from medical images is time-consuming and highly dependent on expert interpretation. Automated decision-support systems can assist clinicians by:</p>
<ul data-start="1306" data-end="1424">
<li data-start="1306" data-end="1336">
<p data-start="1308" data-end="1336">Reducing diagnostic workload</p>
</li>
<li data-start="1337" data-end="1361">
<p data-start="1339" data-end="1361">Increasing consistency</p>
</li>
<li data-start="1362" data-end="1395">
<p data-start="1364" data-end="1395">Highlighting suspicious regions</p>
</li>
<li data-start="1396" data-end="1424">
<p data-start="1398" data-end="1424">Supporting early detection</p>
</li>
</ul>
<p data-start="1426" data-end="1603">However, many deep learning studies focus solely on accuracy and ignore interpretability, data leakage risks, and medical evaluation metrics. This research addresses those gaps.</p>
<h3 data-start="1605" data-end="1632">2.2 Research Objectives</h3>
<ul data-start="1634" data-end="1937">
<li data-start="1634" data-end="1697">
<p data-start="1636" data-end="1697">Develop a robust <strong data-start="1653" data-end="1697">multi-class cancer classification system</strong></p>
</li>
<li data-start="1698" data-end="1737">
<p data-start="1700" data-end="1737">Minimize overfitting and data leakage</p>
</li>
<li data-start="1738" data-end="1772">
<p data-start="1740" data-end="1772">Compare modern CNN architectures</p>
</li>
<li data-start="1773" data-end="1830">
<p data-start="1775" data-end="1830">Evaluate models using <strong data-start="1797" data-end="1830">clinically meaningful metrics</strong></p>
</li>
<li data-start="1831" data-end="1881">
<p data-start="1833" data-end="1881">Provide <strong data-start="1841" data-end="1866">visual explainability</strong> using Grad-CAM</p>
</li>
<li data-start="1882" data-end="1937">
<p data-start="1884" data-end="1937">Produce publication-ready analysis and visualizations</p>
</li>
</ul>
<hr data-start="1939" data-end="1942">
<h2 data-start="1944" data-end="1969">3. Dataset Description</h2>
<h3 data-start="1971" data-end="1998">3.1 Dataset Composition</h3>
<p data-start="2000" data-end="2068">The dataset consists of medical images from three cancer categories:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Class | Description
-- | --
Blood Cancer | Microscopic blood smear images
Lung Cancer | Radiological / histopathological lung images
Skin Cancer | Dermoscopic skin lesion images

</div></div>
<p data-start="5046" data-end="5135">EfficientNetB0 is favored due to better generalization, fewer parameters, and efficiency.</p>
<hr data-start="5137" data-end="5140">
<h2 data-start="5142" data-end="5176">8. Explainability with Grad-CAM</h2>
<p data-start="5178" data-end="5244">Grad-CAM was integrated to visualize class-discriminative regions:</p>
<ul data-start="5246" data-end="5358">
<li data-start="5246" data-end="5277">
<p data-start="5248" data-end="5277">Highlights pathological areas</p>
</li>
<li data-start="5278" data-end="5329">
<p data-start="5280" data-end="5329">Confirms model decisions are medically meaningful</p>
</li>
<li data-start="5330" data-end="5358">
<p data-start="5332" data-end="5358">Reduces black-box behavior</p>
</li>
</ul>
<h3 data-start="5360" data-end="5380">Key Observations</h3>
<ul data-start="5381" data-end="5544">
<li data-start="5381" data-end="5433">
<p data-start="5383" data-end="5433">Skin cancer predictions focus on lesion boundaries</p>
</li>
<li data-start="5434" data-end="5488">
<p data-start="5436" data-end="5488">Lung cancer predictions highlight structural regions</p>
</li>
<li data-start="5489" data-end="5544">
<p data-start="5491" data-end="5544">Blood cancer predictions focus on cellular morphology</p>
</li>
</ul>
<p data-start="5546" data-end="5592">This enhances clinical trust and transparency.</p>
<hr data-start="5594" data-end="5597">
<h2 data-start="5599" data-end="5644">9. Overfitting and Data Leakage Mitigation</h2>
<p data-start="5646" data-end="5679">Multiple safeguards were applied:</p>
<ul data-start="5681" data-end="5843">
<li data-start="5681" data-end="5713">
<p data-start="5683" data-end="5713">Training–validation separation</p>
</li>
<li data-start="5714" data-end="5750">
<p data-start="5716" data-end="5750">No augmentation on validation data</p>
</li>
<li data-start="5751" data-end="5788">
<p data-start="5753" data-end="5788">Fine-tuning limited to upper layers</p>
</li>
<li data-start="5789" data-end="5819">
<p data-start="5791" data-end="5819">Use of Cohen’s Kappa and MCC</p>
</li>
<li data-start="5820" data-end="5843">
<p data-start="5822" data-end="5843">Grad-CAM verification</p>
</li>
</ul>
<p data-start="5845" data-end="5913">These measures confirm that high accuracy is <strong data-start="5890" data-end="5912">not due to leakage</strong>.</p>
<hr data-start="5915" data-end="5918">
<h2 data-start="5920" data-end="5938">10. Limitations</h2>
<ul data-start="5940" data-end="6036">
<li data-start="5940" data-end="5961">
<p data-start="5942" data-end="5961">Single dataset used</p>
</li>
<li data-start="5962" data-end="6003">
<p data-start="5964" data-end="6003">Cross-modality confusion (Skin vs Lung)</p>
</li>
<li data-start="6004" data-end="6036">
<p data-start="6006" data-end="6036">No external validation dataset</p>
</li>
</ul>
<p data-start="6038" data-end="6094">These limitations are acknowledged and discussed openly.</p>
<hr data-start="6096" data-end="6099">
<h2 data-start="6101" data-end="6119">11. Future Work</h2>
<ul data-start="6121" data-end="6252">
<li data-start="6121" data-end="6150">
<p data-start="6123" data-end="6150">External dataset validation</p>
</li>
<li data-start="6151" data-end="6188">
<p data-start="6153" data-end="6188">Vision Transformer (ViT) comparison</p>
</li>
<li data-start="6189" data-end="6219">
<p data-start="6191" data-end="6219">Class-specific preprocessing</p>
</li>
<li data-start="6220" data-end="6252">
<p data-start="6222" data-end="6252">Clinical deployment evaluation</p>
</li>
</ul>
<hr data-start="6254" data-end="6257">
<h2 data-start="6259" data-end="6288">12. Ethical Considerations</h2>
<p data-start="6290" data-end="6471">This system is <strong data-start="6305" data-end="6351">not intended for direct clinical diagnosis</strong>. It is designed as a <strong data-start="6373" data-end="6407">decision-support research tool</strong> and must be validated extensively before real-world deployment.</p>
<hr data-start="6473" data-end="6476">
<h2 data-start="6478" data-end="6495">13. Conclusion</h2>
<p data-start="6497" data-end="6824">This research demonstrates that <strong data-start="6529" data-end="6569">EfficientNet-based transfer learning</strong>, combined with <strong data-start="6585" data-end="6635">careful training strategies and explainable AI</strong>, can achieve highly accurate and interpretable multi-cancer classification. The system balances performance with transparency, making it suitable for academic and future clinical research.</p>
<hr data-start="6826" data-end="6829">
<h2 data-start="6831" data-end="6844">14. Author</h2>
<p data-start="6846" data-end="6925"><strong data-start="6846" data-end="6874">Md. Masudur Rahman Rabby</strong><br data-start="6874" data-end="6877">
Department of Computer Science and Engineering</p><!--EndFragment-->
</body>
</html>
# LaunchCheck

Will your idea light up Kickstarter? LaunchCheck scores a crowdfunding campaign before launch and shows what is lifting or sinking its odds.

**Live site:** https://ddd982.github.io/launchcheck/

- Model: logistic regression trained on 331,672 finished Kickstarter campaigns (2009–2017, Kaggle "Kickstarter Projects"), using only pre-launch information; title meaning from pretrained spaCy word vectors.
- Test: trained on 2009–2016, tested on 43,419 campaigns launched in 2017: 69.4% accuracy vs 57.5% for always guessing "fails".
- The model runs entirely in the browser (`index.html` is self-contained).

Class prototype for a final MVP pitch at Brandeis University. Pro features are switched on in demo mode; no payment is taken. The AI title optimizer works only inside Claude.

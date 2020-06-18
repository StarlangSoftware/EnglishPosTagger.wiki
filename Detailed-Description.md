+ [PosTagger](#postagger)

## PosTagger

To train the PosTagger which is used for English pos tagging 

	void train(PosTaggedCorpus corpus)
	
To save the trained PosTagger model

	void saveModel()
	
To load an already trained PosTagger model

	void loadModel()
	
To tag a sentence, using a newly trained or loaded PosTagger model

	Sentence posTag(Sentence sentence)
	

3 different PosTagger models are supported. The one that is used to tag the sentences with a random tag

	DummyPosTagger
	
the one that tags the word with the most used tag for a given word 

	NaivePosTagger
	
the one that does an Hmm based training and tags the words accordingly 

	HmmPosTagger

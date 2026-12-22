# policing-equity-clustering-2011-2015
## Policing Equity: Clustering Boston Police Field Interviews, 2011–2015

----------------------------------------------------------------------------------------
This	project	studies	the	Boston	Police	Departmentʼs	field	interview	records	for	2011	to	2015.	A	field	interview	is	a	police	stop	in	which	an	officer	questions	a	person, and	may	search	them.	Each	record	describes	the	stop:	when	and	where	it	happened,	why	it	was	made,	whether	a	search	took	place,	how	it	ended,	and	details	of	the person	stopped. The	project	asks	two	questions.	First,	do	the	stops	form	natural	groups	of	similar	incidents?	Second,	within	those	groups,	does	the	race	of	the	people	stopped	differ? Answering	them	means	cleaning	the	records,	describing	them,	reducing	many	categorical	columns	to	a	smaller	set	of	components,	grouping	the	stops	with	k-means clustering,	and	testing	whether	race	and	cluster	are	related. The	raw	file	has	152,230	records	and	34	columns.	The	study	covers	1	January	2011	to	31	December	2015,	which	leaves	150,775	records. Task	2	“Policing	Equityˮ,	DLBDSEDAV01	Exploratory	Data	Analysis	and	Visualization,	IU	Internationale	Hochschule.

### Tools

- Python	3.13	in	a	Jupyter	Notebook
- pandas	for	loading,	cleaning,	grouping	and	tables
- numpy	for	numerical	arrays	and	missing-value	markers
- matplotlib	and	seaborn	for	all	charts
- scipy.stats	( chi2_contingency )	for	the	chi-square	test
- scikit-learn	for	OneHotEncoder ,	StandardScaler ,	PCA ,	gc	(standard	library)	to	free	memory	after	the	large	steps Data	cleaning KMeans ,	MiniBatchKMeans	and	silhouette_score
- gc	(standard	library)	to	free	memory	after	the	large	steps


### Data Cleaning

The	raw	file	has	152,230	rows	and	34	columns.	Cleaning	produced	150,775	rows	and	18	kept	columns.


- Dates:	the	incident	date	is	converted	to	a	real	date.	Only	stops	from	1	January	2011	to	31	December	2015	are	kept,	which	removes	1,455	rows.	The	raw	file includes	dates	before	2011	and	future	dates	up	to	2044.
  
- Columns:	each	of	the	34	columns	gets	a	decision	(CLUSTER,	DESCRIBE,	CHECK,	ID	or	DROP)	with	a	reason.	Fifteen	columns	are	dropped,	including	INCIDENT_TIME	(always	00:00)	and	the	free-text	street	address.

- Ages:	ages	below	10	or	above	100	are	set	to	missing,	not	filled.	This	leaves	4,119	missing	ages	(2.7%).

- Race:	labels	such	as	B(Black)	are	standardised	to	BLACK,	WHITE	and	so	on.	The	placeholders	NO	DATA	ENTERED	and	UNKNOWN	are	treated	as	missing, which	leaves	144,177	stops	(95.6%)	with	a	recorded	race.

- Blank	fields:	blank	search	fields	become	NONE	RECORDED,	blank	reasons	become	NOT	RECORDED,	and	blank	vehicle-party	values	become	NOT APPLICABLE.	This	keeps	every	row	complete	without	inventing	values.

- Duplicates:	exact	duplicate	rows	are	removed.	None	remain	in	the	study	window.

- Types:	thirteen	text	columns	are	stored	as	categories.


### Exploratory	findings

- Race:	of	the	stops	with	a	recorded	race,	61.3%	are	Black,	23.8%	White,	13.7%	Hispanic,	and	under	1%	each	for	Asian	or	Pacific	Islander,	Middle	Eastern	or East	Indian,	and	American	Indian	or	Alaskan	Native.
  
- Trend	by	year:	the	Black	share	rises	from	60.2%	in	2011	to	63.2%	in	2015,	and	the	White	share	falls	from	25.8%	to	20.6%.	2015	has	only	9,494	stops,	so	it	is an	incomplete	year.

- Gender:	88.2%	of	stops	involve	male	subjects	and	11.7%	female.

- Reasons:	Investigative	is	the	most	common	recorded	reason	for	every	race	shown.	Radio	calls	are	a	larger	share	of	White	stops	(15.1%)	than	Black	stops (8.4%).

- Day	of	week:	Friday	is	the	busiest	day	(23,676	stops)	and	Sunday	the	quietest	(16,453).

- Districts:	the	ten	busiest	districts	hold	about	97%	of	stops.	B2	and	B3	together	account	for	about	42%.

### Feature	engineering	and	clustering

- Features:	six	categorical	columns	( subject_gender ,	incident_reason ,	district ,	search_conducted ,	search_basis ,	disposition )	are	one-hot encoded,	with	rare	categories	grouped.	Age	is	scaled.	Race	is	not	a	feature,	so	the	equity	check	is	applied	afterwards.	The	matrix	has	39	columns.

- PCA:	13	components	explain	86.7%	of	the	variance,	the	smallest	number	above	the	85%	threshold.	The	first	component	explains	27.3%.

- Choosing	K:	the	silhouette	score	is	highest	at	K	=	8	(0.213)	and	K	=	2	(0.207).	It	is	lower	at	K	=	4	(0.167).	The	notebook	uses	K	=	4	for	description.



### References

- [Dataset	author	or	organisation].	(2016).	Boston	Police	Department	field	interviews	2011-2015	(11-00091)	[Data	set].	Kaggle.	[URL].	Accessed	[date]. 

- Arthur,	D.,	&	Vassilvitskii,	S.	(2007).	k-means++:	The	advantages	of	careful	seeding.	In	Proceedings	of	the	Eighteenth	Annual	ACM-SIAM	Symposium	on	Discrete Algorithms	(pp.	1027-1035).	Society	for	Industrial	and	Applied	Mathematics.

- Course:	[Name],	Task	2	“Policing	Equityˮ,	DLBDSEDAV01	Exploratory	Data	Analysis	and	Visualization,	IU	Internationale	Hochschule.	[Date].

- Cramér,	H.	(1946).	Mathematical	Methods	of	Statistics.	Princeton	University	Press.

- Harris,	C.	R.,	Millman,	K.	J.,	van	der	Walt,	S.	J.,	et	al.	(2020).	Array	programming	with	NumPy.	Nature,	585,	357-362.	https://numpy.org

- Hunter,	J.	D.	(2007).	Matplotlib:	A	2D	graphics	environment.	Computing	in	Science	&	Engineering,	9(3),	90-95.	https://matplotlib.org

- Jolliffe,	I.	T.	(2002).	Principal	Component	Analysis	(2nd	ed.).	Springer.

- Kluyver,	T.,	Ragan-Kelley,	B.,	Pérez,	F.,	et	al.	(2016).	Jupyter	Notebooks:	a	publishing	format	for	reproducible	computational	workflows.	In	Positioning	and	Power	in Academic	Publishing:	Players,	Agents	and	Agendas	(pp.	87-90).	IOS	Press.	https://jupyter.org

- Lloyd,	S.	P.	(1982).	Least	squares	quantization	in	PCM.	IEEE	Transactions	on	Information	Theory,	28(2),	129-137.

- McKinney,	W.	(2010).	Data	structures	for	statistical	computing	in	Python.	In	Proceedings	of	the	9th	Python	in	Science	Conference	(pp.	56-61). https://pandas.pydata.org

- Pearson,	K.	(1900).	On	the	criterion	that	a	given	system	of	deviations	from	the	probable	in	the	case	of	a	correlated	system	of	variables	is	such	that	it	can	be	reasonably supposed	to	have	arisen	from	random	sampling.	Philosophical	Magazine,	50(302),	157-175.

- Pedregosa,	F.,	Varoquaux,	G.,	Gramfort,	A.,	Michel,	V.,	Thirion,	B.,	Grisel,	O.,	et	al.	(2011).	Scikit-learn:	Machine	learning	in	Python.	Journal	of	Machine	Learning Research,	12,	2825-2830.	https://scikit-learn.org

- Python	Software	Foundation.	(2024).	Python	Language	Reference,	version	3.13.	https://docs.python.org/3.13/

- Rousseeuw,	P.	J.	(1987).	Silhouettes:	A	graphical	aid	to	the	interpretation	and	validation	of	cluster	analysis.	Journal	of	Computational	and	Applied	Mathematics,	20, 53-65.

- Virtanen,	P.,	Gommers,	R.,	Oliphant,	T.	E.,	et	al.	(2020).	SciPy	1.0:	Fundamental	algorithms	for	scientific	computing	in	Python.	Nature	Methods,	17,	261-272. https://scipy.org

- Waskom,	M.	(2021).	seaborn:	Statistical	data	visualization.	Journal	of	Open	Source	Software,	6(60),	3021.	https://seaborn.pydata.org











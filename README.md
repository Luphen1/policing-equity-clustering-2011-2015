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

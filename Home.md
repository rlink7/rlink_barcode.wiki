We discuss patient IDs for the [R-LiNK project](https://rlink.eu.com).

## Recruitment and acquisition sites

Recruitment and acquisition sites are uniquely identified by a 2-digit string and a standardized name:

| ID | NAME              | Sponsor                                                                            | Recruitment and acquisition sites                                                                                             |
|---:|:------------------|:-----------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------|
| 01 | PARIS             | [AP-HP](https://www.aphp.fr)                                                       | [Hôpital Fernand-Widal](https://www.aphp.fr/contenu/hopital-fernand-widal)<br/>[Centre Cardiologique du Nord](http://ccn.fr) |
| 02 | COLOMBES          | [AP-HP](https://www.aphp.fr)                                                       | [Hôpital Louis-Mourier](https://www.aphp.fr/contenu/hopital-louis-mourier)<br/>[Centre Cardiologique du Nord](http://ccn.fr) |
| 03 | BESANCON          | [INSERM](https://www.inserm.fr)                                                    | [Centre hospitalier régionnal universitaire de Besançon](https://www.chu-besancon.fr)                                        |
| 04 | DRESDEN           | [Technische Universität Dresden](https://tu-dresden.de)                            | [Universitätsklinikum Carl Gustav Carus](https://www.uniklinikum-dresden.de)                                                 |
| 05 | MUNICH            | [LMU München](https://www.uni-muenchen.de)                                         | [Klinikum der Ludwig-Maximilians-Universität München](https://www.klinikum.uni-muenchen.de)                                  |
| 06 | FRANKFURT         | [Universitätsklinikum Frankfurt am Main](https://www.kgu.de)                       |                                                                                                                              |
| 07 | BARCELONA_CLINIC  | [Institut d'Investigacions Biomèdiques August Pi i Sunyer](http://www.idibaps.org) |                                                                                                                              |
| 08 | BARCELONA_BETA    | [Institut Hospital del Mar d'Investigacions Mèdiques](https://www.imim.es)         | [Barcelonaβeta Brain Research Center](https://www.barcelonabeta.org)                                                         |
| 09 | LONDON            | [King's College London](https://www.kcl.ac.uk)                                     |                                                                                                                              |
| 10 | NEWCASTLE         | [Newcastle University](https://www.ncl.ac.uk)                                      |                                                                                                                              |
| 11 | COPENHAGEN        | [Københavns Universitet](https://www.ku.dk)                                        | [Rigshospitalet](https://www.rigshospitalet.dk/)                                                                             |
| 12 | GOTEBORG          | [Göteborgs universitet](https://www.gu.se)                                         | [Sahlgrenska Universitetssjukhuset](https://www.sahlgrenska.se)                                                              |
| 13 | OSLO              | [Universitetet i Oslo](https://www.uio.no)                                         |                                                                                                                              |
| 14 | BERGEN            | [Universitetet i Oslo](https://www.uio.no)                                         |                                                                                                                              |
| 15 | MILAN             | [Università degli Studi di Milano](http://www.unimi.it)                            | [Fondazione IRCCS Ca' Granda Ospedale Maggiore Policlinico](https://www.policlinico.mi.it)                                   |
| 16 | BRESCIA           | [Università degli Studi di Milano](http://www.unimi.it)                            | [ASST Spedali Civili](http://www.asst-spedalicivili.it)                                                                      |

## Patients

Patients are uniquely identified by a 6-character string, starting with the 2 digits identifying the recruitment centre followed by a dash and the 3 digits of the sequence number of patients within their recruitment centre. For example patient 99 from _GOTHENBURG_ would be identified as:
```
12-099
```

## Time points

The project has two main time points, for MRI acquisition and biological samples collection. Each time point is identified by a 3-character string, starting with _M_ for month:

|  ID | Time point                        |
|----:|:----------------------------------|
| M00 | Before lithium initiation         |
| M03 | 12 weeks after lithium initiation |

## Samples and data

Biological samples and data collected at a specific point in time are uniquely identified by a 10-character string, the 6-character patient identifier followed by a dash and the 3-character identifier of the time point. For example samples obtained from patient 99 from _MUNICH_ 12 weeks after lithium initiation would be identified as:
```
05-099-M03
```

On the other hand, time series cannot be associated to a specific point in time and are therefore simply identified by the 6-character patient identifier.
```
-----------------------------------------------------------|---------|----------|---------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------
File                                                       | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-----------------------------------------------------------|---------|----------|---------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------
All files                                                  |   83.33 |    71.41 |   82.86 |   83.63 |
 node_modules_linux/encoding/lib                           |    17.5 |        0 |       0 |    17.5 |
  encoding.js                                              |    8.33 |        0 |       0 |    8.33 | 21-106
  iconv-loader.js                                          |     100 |      100 |     100 |     100 |
 src/components                                            |   90.91 |    66.67 |   85.71 |   90.91 |
  App.tsx                                                  |     100 |       50 |     100 |     100 | 26
  Layout.js                                                |   88.24 |       75 |      80 |   88.24 | 54-55
  Routes.js                                                |     100 |      100 |     100 |     100 |
 src/components/AccountSettings                            |   94.59 |       75 |   95.45 |   94.59 |
  AccountSettings.js                                       |     100 |      100 |     100 |     100 |
  ChangeEmailForm.js                                       |   90.91 |    42.86 |   85.71 |   90.91 | 26,80
  ChangePasswordForm.js                                    |   95.74 |       84 |     100 |   95.74 | 78,140
 src/components/Apps                                       |     100 |      100 |     100 |     100 |
  Apps.tsx                                                 |     100 |      100 |     100 |     100 |
 src/components/Apps/AppDetail                             |   86.36 |       50 |   83.33 |   86.36 |
  AppDetail.tsx                                            |   86.36 |       50 |   83.33 |   86.36 | 57-64
 src/components/Apps/AppDetail/InstallAppModal             |   84.48 |    51.67 |   83.33 |   84.88 |
  ClusterPicker.tsx                                        |   95.24 |    41.67 |      90 |   95.24 | 88
  InstallAppForm.js                                        |   89.66 |    42.86 |   77.78 |   89.66 | 51-52,126
  InstallAppModal.js                                       |   83.48 |    65.52 |   82.14 |   84.07 | 54-55,65,100-103,118,126,131-134,145,154-157,168,177,215,307
  utils.ts                                                 |   55.56 |       20 |     100 |   55.56 | 13-31
 src/components/Apps/AppsList                              |   80.52 |    64.29 |   76.19 |   83.33 |
  AppsList.tsx                                             |   64.86 |       20 |      50 |    69.7 | 33-44,97-107
  utils.tsx                                                |      95 |    88.89 |     100 |   94.87 | 21,53
 src/components/Auth                                       |    88.3 |    87.18 |      96 |    88.3 |
  AdminLogin.tsx                                           |     100 |      100 |     100 |     100 |
  Login.tsx                                                |   96.67 |      100 |   88.89 |   96.67 | 64
  Logout.js                                                |   64.29 |    71.43 |     100 |   64.29 | 19,32-33,38-39
  OAuthCallback.js                                         |   94.44 |      100 |     100 |   94.44 | 31
  parseErrorMessages.js                                    |   63.64 |    78.57 |     100 |   63.64 | 11,17-18,23
 src/components/Auth/CP                                    |   15.28 |        0 |       0 |   15.28 |
  CPAuthProvider.tsx                                       |     6.9 |        0 |       0 |     6.9 | 16-63
  CPLoginButton.tsx                                        |    37.5 |        0 |       0 |    37.5 | 15-21
  CPLoginPage.tsx                                          |   10.71 |        0 |       0 |   10.71 | 14,22-68
  CPLoginStatusText.tsx                                    |   42.86 |        0 |       0 |   42.86 | 6-8,16-18
 src/components/Cluster                                    |     100 |      100 |     100 |     100 |
  Cluster.js                                               |     100 |      100 |     100 |     100 |
 src/components/Cluster/AZSelection                        |   92.31 |       75 |   85.71 |   92.31 |
  AZSelection.tsx                                          |     100 |      100 |   83.33 |     100 |
  AZSelectionAutomatic.tsx                                 |     100 |       75 |     100 |     100 | 41
  AZSelectionCheckbox.tsx                                  |   85.71 |      100 |      50 |   85.71 | 38
  AZSelectionManual.tsx                                    |   82.35 |       70 |     100 |   82.35 | 53-55
  AZSelectionNotSpecified.tsx                              |     100 |       50 |     100 |     100 | 15
  AZSelectionUtils.tsx                                     |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail                      |   82.07 |    65.29 |    82.4 |   82.23 |
  AvailabilityZonesParser.js                               |   80.77 |    42.86 |   57.14 |   79.17 | 66-75
  AvailabilityZonesWrapper.js                              |     100 |      100 |     100 |     100 |
  CertificateOrgsLabel.js                                  |    87.5 |       50 |     100 |    87.5 | 48
  ClusterApps.js                                           |   83.72 |       70 |   86.96 |   84.71 | 53,177-183,203-207,307-311,317-318,363
  ClusterDetail.js                                         |     100 |      100 |     100 |     100 |
  ClusterDetailView.js                                     |   77.08 |    70.18 |   75.86 |   76.84 | 143-150,155-159,173,181-194,216-225,234,261-263,268
  CredentialInfoRow.js                                     |   42.86 |    30.77 |     100 |   42.86 | 14-45,58
  ExpiryHoursPicker.js                                     |   70.59 |    31.25 |   41.18 |   70.59 | 58-77,96-127,145,167
  KeyPairDetailsModal.js                                   |   23.08 |    16.67 |   33.33 |   23.08 | 14-35,50
  KeyPairs.js                                              |   84.62 |       75 |   84.62 |   84.62 | 56,73,109,165,174,207
  NodePool.tsx                                             |      75 |    32.26 |   81.82 |      75 | 63,145,157-170,198-205,232
  NodePoolDropdownMenu.js                                  |      80 |      100 |      80 |      80 | 43-44
  NodePoolScaling.tsx                                      |   93.33 |    80.65 |     100 |   93.33 | 111
  NodePoolScalingSpotInstancesDetails.tsx                  |   66.67 |    66.67 |     100 |   66.67 | 17-29,67
  NodesRunning.tsx                                         |     100 |     87.5 |     100 |     100 | 29
  PortMappingsRow.js                                       |     100 |      100 |     100 |     100 |
  RegionAndVersions.tsx                                    |   76.92 |       70 |      80 |   83.33 | 41-43
  ScaleClusterModal.js                                     |   96.25 |    93.55 |   94.12 |   96.25 | 67,152,249
  ScaleNodePoolModal.js                                    |   73.81 |    40.32 |   88.24 |   74.68 | 55,107,124,130,166-168,178,186,196-214,225-246,302-312
  URIBlock.js                                              |     100 |      100 |     100 |     100 |
  UpgradeClusterModal.js                                   |   73.77 |     61.9 |   71.43 |   73.77 | 62,78,83,113-115,138-151,247-271,288
  V4ClusterDetailTable.js                                  |     100 |    83.33 |     100 |     100 | 84-88
  V5ClusterDetailTable.js                                  |   95.12 |    86.84 |   96.97 |   94.94 | 229,502-506
  V5ClusterDetailTableNodePoolScaling.tsx                  |     100 |      100 |     100 |     100 |
  V5ClusterDetailTableSpotInstancesTab.tsx                 |   84.62 |    66.67 |     100 |   84.62 | 42,53
  WorkerNodesAWS.js                                        |     100 |    56.25 |     100 |     100 | 24-81
  WorkerNodesAzure.js                                      |     100 |       50 |     100 |     100 | 38-64
  WorkerNodesKVM.js                                        |     100 |       50 |     100 |     100 | 16-31
 src/components/Cluster/ClusterDetail/AddNodePool          |   75.33 |     67.5 |   60.53 |   76.39 |
  AddNodePool.js                                           |      72 |    68.42 |   54.84 |   73.11 | 99-109,115-124,138,143,149,157-158,171-172,187,237,252,256,263,269,277,317-323,338-340,421-436
  AddNodePoolMachineType.tsx                               |     100 |      100 |      50 |     100 |
  AddNodePoolSpotInstances.tsx                             |      80 |       50 |     100 |      80 | 64,117
  AddNodePoolSpotInstancesAzure.tsx                        |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail/AppDetailsModal      |   81.51 |    71.05 |   86.67 |   81.51 |
  AppDetailsModal.js                                       |   85.33 |    76.92 |   88.24 |   85.33 | 45,50,87,106-110,124-128
  DeleteConfirmFooter.js                                   |     100 |      100 |     100 |     100 |
  EditChartVersionPane.js                                  |     100 |      100 |     100 |     100 |
  InitialPane.js                                           |     100 |    86.67 |     100 |     100 | 78-86
  YamlFileUpload.js                                        |   65.63 |       25 |   77.78 |   65.63 | 26-38,53-64,69-70
 src/components/Cluster/ClusterDetail/ClusterLabels        |   91.67 |    75.61 |   84.62 |   91.67 |
  ClusterLabels.tsx                                        |   88.46 |    93.75 |      70 |   88.46 | 52,93,107
  DeleteLabelButton.tsx                                    |     100 |      100 |     100 |     100 |
  EditLabelTooltip.tsx                                     |   90.91 |       64 |   91.67 |   90.91 | 139-142
 src/components/Cluster/ClusterDetail/Ingress              |     100 |       90 |     100 |     100 |
  Components.tsx                                           |     100 |      100 |     100 |     100 |
  Ingress.tsx                                              |     100 |      100 |     100 |     100 |
  InstallIngressButton.tsx                                 |     100 |    86.36 |     100 |     100 | 119-122
  Instructions.tsx                                         |     100 |      100 |     100 |     100 |
  Option.tsx                                               |     100 |      100 |     100 |     100 |
  Ports.tsx                                                |     100 |      100 |     100 |     100 |
  util.ts                                                  |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail/InstanceTypeSelector |   70.59 |     37.5 |   16.67 |   70.59 |
  InstanceTypeRow.tsx                                      |      50 |        0 |       0 |      50 | 28-38
  InstanceTypeSelector.tsx                                 |   81.82 |       50 |   33.33 |   81.82 | 68-90
 src/components/Cluster/ClusterDetail/KeypairCreateModal   |     100 |      100 |     100 |     100 |
  AddKeyPairErrorTemplate.tsx                              |     100 |      100 |     100 |     100 |
  AddKeyPairGenericError.tsx                               |     100 |      100 |     100 |     100 |
  AddKeyPairServiceUnavailableError.tsx                    |     100 |      100 |     100 |     100 |
  AddKeyPairSuccessTemplate.tsx                            |     100 |      100 |     100 |     100 |
  AddKeyPairTemplate.tsx                                   |     100 |      100 |     100 |     100 |
  DownloadKubeconfigButton.tsx                             |     100 |      100 |     100 |     100 |
  KeyPairCreateModal.tsx                                   |     100 |      100 |     100 |     100 |
  Utils.ts                                                 |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail/MasterNodes          |     100 |    91.67 |     100 |     100 |
  MasterNodes.tsx                                          |     100 |       75 |     100 |     100 | 67-73
  MasterNodesConverter.tsx                                 |     100 |      100 |     100 |     100 |
  MasterNodesInfo.tsx                                      |     100 |      100 |     100 |     100 |
  MasterNodesUtils.ts                                      |     100 |      100 |     100 |     100 |
 src/components/Cluster/ClusterDetail/UserInstalledApps    |   84.21 |    66.67 |    87.5 |   84.21 |
  InstalledApp.js                                          |     100 |       40 |     100 |     100 | 40-48
  UserInstalledApps.js                                     |   76.92 |    85.71 |      80 |   76.92 | 52-57
 src/components/Cluster/NewCluster                         |   77.17 |    69.23 |    62.5 |   79.71 |
  ClusterCreationDuration.js                               |     100 |       50 |     100 |     100 | 12-15
  CreateNodePoolsCluster.js                                |   75.68 |    58.33 |      64 |   76.06 | 132-145,156,171,187-192,198-199,209-211,291,369-370
  CreateRegularCluster.js                                  |   72.97 |    75.93 |      50 |    80.3 | 71-77,129,159-164,197,212,216,220,233,246,281,456
  KVMWorkerConfiguration.tsx                               |      60 |      100 |       0 |      60 | 23,34
  MasterNodes.tsx                                          |     100 |      100 |     100 |     100 |
  NewClusterWrapper.tsx                                    |   88.46 |    83.33 |   71.43 |   88.46 | 61,91,110
  ProviderCredentials.js                                   |   53.33 |       40 |     100 |   53.33 | 30-43,60
  V4AvailabilityZonesSelector.js                           |     100 |      100 |      50 |     100 |
 src/components/Cluster/NewCluster/ReleaseSelector         |   77.14 |    77.78 |   68.42 |   77.94 |
  ReleaseRow.tsx                                           |   63.16 |    85.71 |      50 |   63.16 | 44-46,86,107-126
  ReleaseSelector.tsx                                      |   82.35 |       75 |   88.89 |   83.67 | 82-84,113-115,120,251
 src/components/ExceptionNotificationTest                  |       0 |      100 |       0 |       0 |
  ExceptionNotificationTest.tsx                            |       0 |      100 |       0 |       0 | 6-15
 src/components/Footer                                     |     100 |      100 |     100 |     100 |
  Footer.tsx                                               |     100 |      100 |     100 |     100 |
  FooterUpdateButton.tsx                                   |     100 |      100 |     100 |     100 |
  FooterUtils.ts                                           |     100 |      100 |     100 |     100 |
  FooterVersion.tsx                                        |     100 |      100 |     100 |     100 |
 src/components/ForgotPassword                             |   85.57 |    78.13 |   91.43 |   85.42 |
  ForgotPassword.js                                        |   68.97 |       60 |      90 |   68.97 | 48-74
  SetPassword.js                                           |   92.65 |    86.36 |      92 |   92.54 | 78-83,115-117,167
 src/components/GettingStarted                             |   94.44 |       50 |     100 |   94.44 |
  GettingStarted.js                                        |   94.44 |       50 |     100 |   94.44 | 86
 src/components/GettingStarted/Steps                       |   51.65 |     37.5 |   39.47 |   52.81 |
  ConfigureKubectl.js                                      |   65.22 |    42.86 |      50 |   68.18 | 41-45,53-123,146,152
  ConfigureKubectlAlternative.js                           |   11.54 |        0 |       0 |      12 | 27-312
  InstallIngress.js                                        |   27.27 |      100 |       0 |   27.27 | 14,18-38,94-99
  NextSteps.js                                             |     100 |      100 |     100 |     100 |
  Overview.js                                              |     100 |      100 |     100 |     100 |
  SimpleExample.js                                         |   76.19 |       50 |    87.5 |   76.19 | 26-30,49-56,64
 src/components/Home                                       |   94.63 |    86.59 |   94.74 |   95.21 |
  ClusterDashboardItem.js                                  |    97.3 |    81.25 |     100 |     100 | 156,321-323
  ClusterDashboardLoadingPlaceholder.js                    |     100 |      100 |     100 |     100 |
  ClusterDashboardNodes.tsx                                |      80 |    66.67 |     100 |      80 | 17
  ClusterDashboardResourcesV4.js                           |     100 |    83.33 |     100 |     100 | 38
  ClusterDashboardResourcesV5.js                           |     100 |    82.35 |     100 |     100 | 38,55-59
  ClusterStatus.tsx                                        |     100 |      100 |     100 |     100 |
  Home.js                                                  |   84.21 |    85.71 |   85.71 |   84.21 | 90-91,97-101
 src/components/Modals                                     |   95.52 |     90.2 |   93.33 |   95.52 |
  GenericModal.js                                          |     100 |      100 |     100 |     100 |
  Modals.js                                                |   95.31 |     89.8 |   92.86 |   95.31 | 53,132-134
 src/components/Modals/ReleaseDetailsModal                 |   92.21 |    80.95 |   93.33 |   91.89 |
  ReleaseDetailsModal.js                                   |      75 |    42.86 |      75 |      75 | 24-28,40,46
  ReleaseDetailsModalSection.tsx                           |     100 |      100 |     100 |     100 |
  ReleaseDetailsModalUpgradeOptions.tsx                    |   96.43 |      100 |     100 |      96 | 76
  ReleaseDetailsModalUpgradeOptionsBetaDisclaimer.tsx      |     100 |      100 |     100 |     100 |
  ReleaseDetailsModalUpgradeOptionsBetaLabel.tsx           |     100 |      100 |     100 |     100 |
  ReleaseDetailsModalUpgradeOptionsVersion.tsx             |     100 |      100 |     100 |     100 |
 src/components/Organizations                              |     100 |      100 |     100 |     100 |
  Organizations.js                                         |     100 |      100 |     100 |     100 |
 src/components/Organizations/Detail                       |   69.35 |    45.71 |   71.88 |   68.85 |
  Credentials.js                                           |   63.64 |       50 |      50 |   63.64 | 26,36-37,48
  CredentialsDisplay.js                                    |   82.35 |    66.67 |     100 |   82.35 | 26,65,100
  CredentialsForm.js                                       |    3.85 |        0 |       0 |    3.85 | 16-213
  Detail.js                                                |   90.91 |    83.33 |     100 |   90.91 | 24-31
  View.js                                                  |   91.67 |    85.71 |   93.33 |    91.3 | 87-91,308
 src/components/Organizations/List                         |     100 |      100 |     100 |     100 |
  List.js                                                  |     100 |      100 |     100 |     100 |
 src/components/RUM                                        |   83.33 |       50 |     100 |     100 |
  RUMActionTarget.tsx                                      |   83.33 |       50 |     100 |     100 | 17
 src/components/SignUp                                     |   97.41 |    89.58 |   97.22 |   97.41 |
  SignUp.js                                                |   97.12 |    93.18 |   96.67 |   97.12 | 42,105-106
  StatusMessage.js                                         |     100 |       50 |     100 |     100 | 71-75
  TermsOfService.js                                        |     100 |      100 |     100 |     100 |
 src/components/UI/Controls                                |   89.66 |       80 |   83.33 |   92.86 |
  Button.js                                                |     100 |      100 |     100 |     100 |
  DropdownMenu.js                                          |   86.96 |        0 |   81.82 |   90.91 | 83,87
 src/components/UI/Controls/ExpandableSelector             |     100 |      100 |     100 |     100 |
  Items.tsx                                                |     100 |      100 |     100 |     100 |
  Selector.tsx                                             |     100 |      100 |     100 |     100 |
 src/components/UI/Controls/Navigation                     |   89.53 |    57.14 |   83.67 |   89.53 |
  Hamburger.js                                             |   83.33 |       50 |   66.67 |   83.33 | 43
  MainMenu.js                                              |     100 |       50 |     100 |     100 | 118-150
  Navigation.js                                            |     100 |      100 |     100 |     100 |
  OrganizationDropdown.js                                  |   77.78 |       50 |      65 |   77.78 | 87-97,105-106,209-216
  UserDropdown.tsx                                         |     100 |    83.33 |     100 |     100 | 112
 src/components/UI/Controls/VersionPicker                  |      96 |      100 |      92 |   95.65 |
  VersionPicker.tsx                                        |   95.24 |      100 |   90.48 |      95 | 164-165
  VersionPickerUtils.ts                                    |     100 |      100 |     100 |     100 |
 src/components/UI/Display                                 |   97.96 |      100 |   90.48 |   97.87 |
  FlashMessage.tsx                                         |     100 |      100 |     100 |     100 |
  RefreshableLabel.js                                      |      95 |      100 |      80 |   94.44 | 60
  ValueLabel.tsx                                           |     100 |      100 |      80 |     100 |
 src/components/UI/Display/Apps                            |      68 |    57.14 |     100 |      68 |
  CatalogTypeLabel.js                                      |      68 |    57.14 |     100 |      68 | 44-47,59-64
 src/components/UI/Display/Apps/AppDetailNew               |      50 |    14.29 |   35.29 |      50 |
  AppDetailPage.tsx                                        |      75 |    23.08 |   46.15 |      75 | 71-83,121,228-302
  utils.tsx                                                |       0 |        0 |       0 |       0 | 9-54
 src/components/UI/Display/Apps/AppList                    |   89.25 |    76.47 |   90.91 |   89.25 |
  App.tsx                                                  |     100 |      100 |     100 |     100 |
  AppIcon.tsx                                              |   84.21 |       50 |     100 |   84.21 | 14,20,57
  AppsListPage.tsx                                         |     100 |     87.5 |     100 |     100 | 79
  CatalogLabel.tsx                                         |     100 |    83.33 |     100 |     100 | 70-71
  SortingDropdown.tsx                                      |   69.23 |       50 |      60 |   69.23 | 65-72
  Toolbar.tsx                                              |   82.35 |    83.33 |      75 |   82.35 | 40,83-85
 src/components/UI/Display/Cluster                         |   83.67 |       95 |      75 |   83.33 |
  AWSAccountID.js                                          |   33.33 |      100 |       0 |   33.33 | 6-17
  ClusterDetailPreinstalledApp.js                          |     100 |      100 |     100 |     100 |
  ClusterIDLabel.js                                        |   73.33 |       75 |   66.67 |   73.33 | 45-48,52
  InstanceType.tsx                                         |     100 |      100 |     100 |     100 |
  KubernetesVersionLabel.tsx                               |     100 |      100 |     100 |     100 |
 src/components/UI/Display/Cluster/AvailabilityZones       |   94.29 |    60.71 |   85.71 |   94.29 |
  AvailabilityZonesLabel.js                                |      92 |    54.17 |      80 |      92 | 113-114
  AvailabilityZonesLabels.js                               |     100 |      100 |     100 |     100 |
 src/components/UI/Display/Cluster/ClusterCreation         |   91.67 |      100 |   83.33 |   91.67 |
  ClusterCreationLabelSpan.tsx                             |     100 |      100 |     100 |     100 |
  Headline.tsx                                             |     100 |      100 |     100 |     100 |
  HorizontalLine.tsx                                       |     100 |      100 |     100 |     100 |
  Section.tsx                                              |     100 |      100 |     100 |     100 |
  StyledInput.tsx                                          |   66.67 |      100 |       0 |   66.67 | 15
 src/components/UI/Display/Cluster/ClusterEmptyState       |   88.89 |       75 |     100 |   88.89 |
  index.js                                                 |   88.89 |       75 |     100 |   88.89 | 46
 src/components/UI/Display/Cluster/ClusterLabels           |     100 |      100 |     100 |     100 |
  DeleteLabelButton.tsx                                    |     100 |      100 |     100 |     100 |
  EditValueTooltip.tsx                                     |     100 |      100 |     100 |     100 |
  LabelWrapper.tsx                                         |     100 |      100 |     100 |     100 |
  ValidationError.tsx                                      |     100 |      100 |     100 |     100 |
 src/components/UI/Display/Cluster/ComponentChangelog      |   88.89 |      100 |   66.67 |   88.89 |
  index.js                                                 |   88.89 |      100 |   66.67 |   88.89 | 36
 src/components/UI/Display/Cluster/ReleaseComponentLabel   |   78.95 |    66.67 |      50 |   78.95 |
  index.js                                                 |   78.95 |    66.67 |      50 |   78.95 | 8,12,23,35
 src/components/UI/Display/Documentation                   |   91.43 |    88.89 |      80 |   91.43 |
  CodeBlock.js                                             |   91.89 |    83.33 |   81.82 |   91.89 | 74,102-103
  FileBlock.js                                             |   89.66 |     87.5 |      75 |   89.66 | 52,97-98
  Line.js                                                  |     100 |      100 |     100 |     100 |
  Styles.js                                                |     100 |      100 |     100 |     100 |
 src/components/UI/Display/Loading                         |   91.67 |       75 |     100 |   91.67 |
  LoadingIndicator.js                                      |     100 |      100 |     100 |     100 |
  LoadingOverlay.js                                        |    87.5 |       75 |     100 |    87.5 | 45
 src/components/UI/Display/OrganizationList                |     100 |       90 |     100 |     100 |
  OrganizationList.js                                      |     100 |      100 |     100 |     100 |
  OrganizationListRow.js                                   |     100 |    83.33 |     100 |     100 | 35
 src/components/UI/Inputs                                  |    90.6 |    82.76 |   80.43 |   90.54 |
  Facets.tsx                                               |   68.75 |       50 |   28.57 |   68.75 | 47,51-52,57-58
  FileInput.tsx                                            |     100 |      100 |     100 |     100 |
  Input.tsx                                                |   86.96 |       70 |   76.92 |   86.96 | 56,63,92
  NumberPicker.js                                          |   88.68 |    83.67 |   90.91 |   88.68 | 175-176,212,227,240,329
  ValidationErrorMessage.js                                |     100 |      100 |     100 |     100 |
  ViewEditName.tsx                                         |     100 |      100 |     100 |     100 |
 src/components/UI/Inputs/CheckBoxInput                    |     100 |      100 |     100 |     100 |
  index.tsx                                                |     100 |      100 |     100 |     100 |
 src/components/UI/Inputs/CurrencyInput                    |     100 |      100 |     100 |     100 |
  index.tsx                                                |     100 |      100 |     100 |     100 |
 src/components/UI/Inputs/RadioInput                       |     100 |      100 |     100 |     100 |
  index.tsx                                                |     100 |      100 |     100 |     100 |
 src/components/UI/Inputs/TextInput                        |     100 |      100 |     100 |     100 |
  index.tsx                                                |     100 |      100 |     100 |     100 |
 src/components/UI/Layout                                  |     100 |      100 |     100 |     100 |
  Aside.js                                                 |     100 |      100 |     100 |     100 |
  DetailList.js                                            |     100 |      100 |     100 |     100 |
  FlexDivs.tsx                                             |     100 |      100 |     100 |     100 |
  LoginFormContainer.js                                    |     100 |      100 |     100 |     100 |
  Section.js                                               |     100 |      100 |     100 |     100 |
  TwoInputArea.js                                          |     100 |      100 |     100 |     100 |
  Well.js                                                  |     100 |      100 |     100 |     100 |
 src/components/UI/Util                                    |   92.86 |    66.67 |     100 |   92.86 |
  EmptyStateDisplay.js                                     |      80 |       50 |     100 |      80 | 11
  Truncated.tsx                                            |     100 |       75 |     100 |     100 | 49
 src/components/UI/Util/ErrorFallback                      |   66.67 |       50 |      50 |   66.67 |
  ErrorFallback.tsx                                        |   71.43 |       50 |     100 |   71.43 | 21,26
  ErrorText.tsx                                            |      50 |      100 |       0 |      50 | 4
 src/components/Users                                      |   91.13 |    80.56 |   79.49 |   90.91 |
  DeleteUserModal.js                                       |     100 |      100 |     100 |     100 |
  InvitesTable.js                                          |     100 |      100 |     100 |     100 |
  UnexpireUserModal.js                                     |     100 |      100 |     100 |     100 |
  Users.js                                                 |   92.31 |    71.43 |   83.33 |   92.31 | 48,78,108,147
  UsersLoader.js                                           |     100 |      100 |     100 |     100 |
  UsersModal.js                                            |     100 |      100 |   33.33 |     100 |
  UsersPlaceholder.js                                      |     100 |      100 |     100 |     100 |
  UsersTable.js                                            |   92.86 |       80 |      80 |   92.31 | 36,57
  UsersUtils.js                                            |   58.33 |       50 |      50 |   58.33 | 17-24
 src/components/Users/InviteUserModal                      |   92.98 |    90.91 |   72.22 |   92.73 |
  InviteUserForm.js                                        |    87.5 |      100 |   42.86 |   85.71 | 27
  InviteUserSuccess.js                                     |     100 |       50 |     100 |     100 | 19
  index.js                                                 |    92.5 |       95 |   88.89 |   92.31 | 48,94-98
 src/components/shared                                     |   81.43 |    76.47 |   68.18 |   82.61 |
  Copyable.js                                              |     100 |      100 |     100 |     100 |
  DocumentTitle.js                                         |     100 |      100 |     100 |     100 |
  ErrorBoundary.tsx                                        |   55.56 |    16.67 |   33.33 |   55.56 | 30,38-39,45
  ImgWithFallback.tsx                                      |   53.33 |     62.5 |      25 |   57.14 | 21-30,51
  NodeCountSelector.js                                     |      90 |      100 |      75 |      90 | 25,57
  Tabs.tsx                                                 |     100 |      100 |     100 |     100 |
 src/images                                                |       0 |        0 |       0 |       0 |
  index.js                                                 |       0 |        0 |       0 |       0 |
 src/lib                                                   |   98.36 |    96.63 |   97.94 |   98.31 |
  Queue.ts                                                 |     100 |      100 |     100 |     100 |
  ReleaseHelper.ts                                         |   96.97 |    94.29 |     100 |   96.83 | 66,151
  Version.ts                                               |   93.55 |     87.5 |      90 |   93.55 | 90,97
  auth0.ts                                                 |     100 |      100 |     100 |     100 |
  flashMessage.ts                                          |   96.43 |      100 |   88.89 |   96.15 | 85
  giantswarmClientPatcher.ts                               |     100 |      100 |     100 |     100 |
  helpers.tsx                                              |     100 |    97.87 |     100 |     100 | 345
  pageVisibilityTracker.ts                                 |     100 |      100 |     100 |     100 |
  passageClient.ts                                         |   95.65 |    83.33 |     100 |   95.65 | 90,173
  passwordValidation.ts                                    |     100 |      100 |     100 |     100 |
  patchedAirbrakeRequester.ts                              |     100 |      100 |     100 |     100 |
  platform.ts                                              |     100 |      100 |     100 |     100 |
  routePath.ts                                             |     100 |      100 |     100 |     100 |
  semver.ts                                                |     100 |      100 |     100 |     100 |
 src/lib/CPAuth                                            |   81.82 |    66.67 |     100 |   81.82 |
  CPAuth.ts                                                |     100 |      100 |     100 |     100 |
  config.ts                                                |   71.43 |       50 |     100 |   71.43 | 6,15
 src/lib/OAuth2                                            |   30.77 |       10 |   23.81 |      32 |
  OAuth2.ts                                                |    38.6 |        0 |      25 |   39.29 | 98-131,143-161,174-178,182-183,187-188,197-198,202-205
  OAuth2CustomMetadata.ts                                  |   66.67 |       50 |     100 |     100 | 22
  OAuth2User.ts                                            |       0 |        0 |       0 |       0 | 17-58
 src/lib/errors                                            |     100 |      100 |     100 |     100 |
  CustomError.ts                                           |     100 |      100 |     100 |     100 |
  ErrorReporter.ts                                         |     100 |      100 |     100 |     100 |
  util.ts                                                  |     100 |      100 |     100 |     100 |
 src/lib/hooks                                             |   98.85 |    90.48 |     100 |   98.85 |
  useCopyToClipboard.ts                                    |     100 |      100 |     100 |     100 |
  useDebounce.ts                                           |     100 |      100 |     100 |     100 |
  useDelayedChange.ts                                      |     100 |      100 |     100 |     100 |
  useDocumentTitle.ts                                      |     100 |      100 |     100 |     100 |
  useError.ts                                              |     100 |      100 |     100 |     100 |
  useInstanceTypeSelectionConfiguration.ts                 |   96.88 |    77.78 |     100 |   96.88 | 28
  usePrevious.ts                                           |     100 |      100 |     100 |     100 |
  useValidatingInternalValue.ts                            |     100 |      100 |     100 |     100 |
 src/model/clients                                         |   67.27 |    45.45 |   82.86 |   67.89 |
  CPClient.ts                                              |       0 |      100 |       0 |       0 | 11-16
  FetchAdapter.ts                                          |       0 |        0 |       0 |       0 | 16-78
  GenericResponse.ts                                       |      70 |      100 |   92.31 |      70 | 111-124
  GiantSwarmClient.ts                                      |     100 |      100 |     100 |     100 |
  HttpClient.ts                                            |     100 |      100 |     100 |     100 |
  SelfClient.ts                                            |     100 |      100 |     100 |     100 |
 src/model/services/controlplane                           |       0 |      100 |       0 |       0 |
  base.ts                                                  |       0 |      100 |       0 |       0 | 13-21
 src/model/services/controlplane/appcatalogs               |       0 |        0 |       0 |       0 |
  appcatalogs.ts                                           |       0 |        0 |       0 |       0 | 11-50
 src/model/services/giantSwarm                             |     100 |      100 |     100 |     100 |
  info.ts                                                  |     100 |      100 |     100 |     100 |
  types.ts                                                 |       0 |        0 |       0 |       0 |
 src/model/services/metadata                               |     100 |      100 |     100 |     100 |
  configuration.ts                                         |     100 |      100 |     100 |     100 |
  types.ts                                                 |       0 |        0 |       0 |       0 |
 src/shared                                                |     100 |      100 |     100 |     100 |
  FeatureFlags.ts                                          |     100 |      100 |     100 |     100 |
 src/shared/constants                                      |     100 |      100 |     100 |     100 |
  authorizationTypes.ts                                    |     100 |      100 |     100 |     100 |
  cssBreakpoints.ts                                        |       0 |        0 |       0 |       0 |
  fallbackMessages.ts                                      |     100 |      100 |     100 |     100 |
  index.ts                                                 |     100 |      100 |     100 |     100 |
  providers.ts                                             |     100 |      100 |     100 |     100 |
  realUserMonitoring.ts                                    |       0 |        0 |       0 |       0 |
  routes.ts                                                |     100 |      100 |     100 |     100 |
  statusCodes.ts                                           |     100 |      100 |     100 |     100 |
 src/stores                                                |   65.69 |    64.44 |   78.57 |   65.91 |
  asynchronousAction.ts                                    |     100 |    66.67 |     100 |     100 | 80
  batchActions.ts                                          |   55.91 |    57.89 |   64.71 |   56.52 | 70-80,84-88,130-160,180-185,221-231,276-311,325,343-368
  callAPIMiddleware.js                                     |      85 |    76.92 |     100 |   83.33 | 11,15,41
  configureStore.ts                                        |   85.71 |    66.67 |     100 |   85.71 | 36
  rootReducer.ts                                           |   83.33 |       50 |     100 |   83.33 | 32
  utils.ts                                                 |   85.71 |       50 |     100 |     100 | 16
 src/stores/appcatalog                                     |    70.5 |     38.4 |   94.83 |   70.77 |
  actions.ts                                               |   62.59 |    31.25 |   94.74 |   62.59 | ...170,177,233,248-256,309,329-348,370-432,457,475-494,525,547-573,590-650,675,693-712,730,778,805-811,827,875,916-942,967,997-1016,1037,1053-1072,1099,1114
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   60.53 |    47.06 |      50 |   63.89 | 44-46,68-78,90-92,102-104
  selectors.ts                                             |   97.06 |    83.33 |     100 |   96.97 | 63
 src/stores/cluster                                        |   83.27 |    77.74 |   88.31 |   83.47 |
  actions.ts                                               |    69.1 |     58.9 |   82.35 |   69.14 | 85-128,203-204,216,235,266-297,320-341,368,374,394-409,438-445,537,568-573,604-611
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   73.68 |    57.14 |      75 |   74.32 | 59-74,86,110-115,157-166,174,188-190
  selectors.ts                                             |   91.53 |    89.74 |   86.67 |   94.23 | 145-148
  utils.ts                                                 |   98.59 |    94.69 |     100 |   98.53 | 135,298
 src/stores/clusterlabels                                  |   82.14 |    57.14 |     100 |   82.14 |
  actions.ts                                               |      80 |       50 |     100 |      80 | 23,37
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |      75 |    66.67 |     100 |      75 | 38-41
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/cpauth                                         |      20 |        0 |       0 |   21.57 |
  actions.ts                                               |    7.14 |        0 |       0 |    8.33 | 24-57,71-78
  constants.ts                                             |     100 |      100 |     100 |     100 |
  middleware.ts                                            |       0 |        0 |       0 |       0 | 9-45
  reducer.ts                                               |   14.29 |        0 |       0 |   14.29 | 18-42
  selectors.ts                                             |       0 |        0 |       0 |       0 | 5
 src/stores/entityerror                                    |   95.83 |    85.71 |     100 |   95.45 |
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   93.75 |       80 |     100 |   92.86 | 34
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/entityloading                                  |   91.67 |    83.33 |     100 |     100 |
  reducer.ts                                               |   90.91 |       75 |     100 |     100 | 17
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/error                                          |     100 |      100 |     100 |     100 |
  actions.ts                                               |     100 |      100 |     100 |     100 |
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |     100 |      100 |     100 |     100 |
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/loading                                        |     100 |      100 |     100 |     100 |
  reducer.ts                                               |     100 |      100 |     100 |     100 |
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/main                                           |   87.22 |    74.07 |   92.11 |   86.86 |
  actions.ts                                               |   79.01 |       30 |      88 |   79.01 | 43,72-77,91,113,128-133,148-173,270-273
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   84.62 |    66.67 |     100 |      84 | 97-99,107-109
  selectors.ts                                             |    96.3 |    90.63 |     100 |      96 | 81,116
 src/stores/metadata                                       |     100 |      100 |     100 |     100 |
  actions.ts                                               |     100 |      100 |     100 |     100 |
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |     100 |      100 |     100 |     100 |
  selectors.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/modal                                          |   93.55 |    94.12 |     100 |   93.55 |
  actions.ts                                               |     100 |      100 |     100 |     100 |
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   93.33 |    94.12 |     100 |   93.33 | 121-129
 src/stores/nodepool                                       |   82.98 |    69.12 |     100 |    83.7 |
  actions.ts                                               |   73.75 |    47.22 |     100 |   75.32 | 57-87,126,166-172,206-215,268-289
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   85.71 |    83.33 |     100 |   85.71 | 37-39
  selectors.ts                                             |   95.45 |     87.5 |     100 |   94.74 | 24
  utils.ts                                                 |     100 |      100 |     100 |     100 |
 src/stores/organization                                   |   77.42 |    53.13 |   82.86 |    77.3 |
  actions.ts                                               |   70.49 |    33.33 |      80 |   70.49 | 52-55,96,136-143,207-218,250,269-276,311-317,335,372-378,434-435,462-508
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   77.78 |    61.54 |     100 |   77.78 | 50-52,60-69
  selectors.ts                                             |     100 |      100 |     100 |     100 |
  utils.ts                                                 |     100 |      100 |     100 |     100 |
 src/stores/releases                                       |   98.44 |    81.82 |     100 |   98.41 |
  actions.ts                                               |   94.44 |     62.5 |     100 |   94.44 | 45
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |     100 |       80 |     100 |     100 | 35
  selectors.ts                                             |     100 |      100 |     100 |     100 |
  utils.ts                                                 |     100 |      100 |     100 |     100 |
 src/stores/router                                         |     100 |      100 |     100 |     100 |
  constants.ts                                             |     100 |      100 |     100 |     100 |
 src/stores/user                                           |   82.18 |    68.75 |     100 |   82.18 |
  actions.ts                                               |   77.78 |     62.5 |     100 |   77.78 | 65-76,104-110,132-139,156,184-195,226-237
  constants.ts                                             |     100 |      100 |     100 |     100 |
  reducer.ts                                               |   82.61 |       75 |     100 |   82.61 | 41-43,68-70
 src/styles                                                |   96.43 |    66.67 |     100 |   96.43 |
  ThemeProvider.tsx                                        |     100 |      100 |     100 |     100 |
  cluster-creation.ts                                      |     100 |      100 |     100 |     100 |
  index.ts                                                 |     100 |      100 |     100 |     100 |
  theme.ts                                                 |      90 |       50 |     100 |      90 | 406
 src/styles/transitions                                    |     100 |      100 |     100 |     100 |
  BaseTransition.js                                        |     100 |      100 |     100 |     100 |
  SlideTransition.js                                       |     100 |      100 |     100 |     100 |
 src/utils                                                 |   95.83 |    92.16 |     100 |   95.79 |
  cachingColorHash.ts                                      |     100 |      100 |     100 |     100 |
  errorUtils.ts                                            |     100 |      100 |     100 |     100 |
  labelUtils.ts                                            |   92.98 |     87.1 |     100 |   92.98 | 64,98,105,112
  localStorageUtils.ts                                     |     100 |      100 |     100 |     100 |
  organizationUtils.ts                                     |     100 |      100 |     100 |     100 |
  realUserMonitoringUtils.ts                               |     100 |      100 |     100 |     100 |
 testUtils                                                 |     100 |    88.89 |     100 |     100 |
  assetsMock.js                                            |     100 |      100 |     100 |     100 |
  ingressCatalogStateMocks.ts                              |     100 |      100 |     100 |     100 |
  preloginState.js                                         |       0 |        0 |       0 |       0 |
  renderUtils.js                                           |     100 |    88.89 |     100 |     100 | 27
 testUtils/mockHttpCalls                                   |   98.33 |    54.55 |   88.89 |   98.31 |
  appCatalogs.js                                           |     100 |      100 |     100 |     100 |
  apps.js                                                  |     100 |      100 |     100 |     100 |
  auth.js                                                  |     100 |      100 |     100 |     100 |
  catalogIndex.js                                          |     100 |      100 |     100 |     100 |
  clusters.js                                              |     100 |      100 |     100 |     100 |
  constantsAndHelpers.js                                   |   95.65 |    54.55 |   88.89 |   95.45 | 29
  index.js                                                 |       0 |        0 |       0 |       0 |
  info.js                                                  |     100 |      100 |     100 |     100 |
  invites.js                                               |     100 |      100 |     100 |     100 |
  keypairs.js                                              |     100 |      100 |     100 |     100 |
  metadata.ts                                              |     100 |      100 |     100 |     100 |
  nodePools.js                                             |     100 |      100 |     100 |     100 |
  organizations.js                                         |     100 |      100 |     100 |     100 |
  releases.js                                              |     100 |      100 |     100 |     100 |
  status.js                                                |     100 |      100 |     100 |     100 |
  user.js                                                  |     100 |      100 |     100 |     100 |
-----------------------------------------------------------|---------|----------|---------|---------|--------------------------------------------------------------------------------------------------------------------------------------------------------------

Test Suites: 92 passed, 92 total
Tests:       611 passed, 611 total
Snapshots:   19 passed, 19 total
Time:        118.21 s
Ran all test suites.
```
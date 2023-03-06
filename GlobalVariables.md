## Order of Precedence of Global Variable Overrides

Global variable values are selected at runtime using values set in the following ways, shown in order of precedence, highest to lowest:

1. Config Provider Framework ->  GVHTTP,GVCONSUL,GVCYBERARK,GVAWS - gv provider's list mentioned in the order of left to right is given the highest priority <br>
    Example: In the above order, gv's defined in aws is given the highest priority
2. Global Variable's defined in the helm chart - envVars section
3. Kuberenetes secrets mentioned in the helm chart - envVarsFromSecrets section (if there are morethan one secret, then the secret which is listed at the last is given priority)
4. Kuberenetes configmaps mentioned in the helm chart - envVarsFromConfigMaps section (if there are morethan one configpamp, then the configpamp which is listed at the last is given priority)
5. Kuberenetes configmaps which gets created using helm chart - configs section is given the lowest priority

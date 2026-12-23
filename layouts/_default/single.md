# {{ .Title }}

{{ with .Description }}> {{ . }}

{{ end }}Canonical: {{ .Permalink }}{{ if not .Date.IsZero }}
Date: {{ .Date.Format "2006-01-02" }}{{ end }}{{ with .Params.tags }}
Tags: {{ delimit . ", " }}{{ end }}

{{ .RawContent }}
